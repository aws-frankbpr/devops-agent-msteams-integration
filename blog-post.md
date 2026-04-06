# Bring AWS DevOps Agent investigation status and findings directly into Microsoft Teams

by Frank Poma | 05 APR 2026 | in DevOps, Cloud Operations, Agentic AI

When [AWS DevOps Agent](https://aws.amazon.com/devops-agent/) investigates a production incident, the root cause analysis and mitigation recommendations it produces are only valuable if they reach the right people at the right time. AWS DevOps Agent includes native integrations with [Slack](https://docs.aws.amazon.com/devopsagent/latest/userguide/connecting-to-ticketing-and-chat-connecting-slack.html), [ServiceNow](https://docs.aws.amazon.com/devopsagent/latest/userguide/connecting-to-ticketing-and-chat-connecting-servicenow.html), and [PagerDuty](https://docs.aws.amazon.com/devopsagent/latest/userguide/connecting-to-ticketing-and-chat-connecting-pagerduty.html) for incident coordination. However, many organizations standardize on Microsoft Teams as their primary collaboration platform and need investigation findings delivered there.

In this post, I show how to build a fully event-driven integration that sends [AWS DevOps Agent](https://aws.amazon.com/devops-agent/) investigation lifecycle notifications — created, in progress, and completed with root cause analysis — to a Microsoft Teams channel using [Amazon EventBridge](https://aws.amazon.com/eventbridge/), [AWS Lambda](https://aws.amazon.com/lambda/), and [Microsoft Power Automate](https://powerautomate.microsoft.com/). The entire solution deploys as a single [AWS CloudFormation](https://aws.amazon.com/cloudformation/) stack with five resources.

## Solution overview

AWS DevOps Agent emits native [Amazon EventBridge](https://aws.amazon.com/eventbridge/) events for each stage of an investigation lifecycle. These are service-emitted events — distinct from [AWS CloudTrail](https://aws.amazon.com/cloudtrail/) API call events — with the source `aws.aidevops` and specific detail types for each status transition:

| Event detail-type | Status | When it fires |
|---|---|---|
| `Investigation Created` | `PENDING_START` | A new investigation backlog task is created |
| `Investigation In Progress` | `IN_PROGRESS` | The agent begins its autonomous analysis |
| `Investigation Completed` | `COMPLETED` | The agent finishes with root cause and findings |

The `Investigation Completed` event includes a `summary_record_id` field, and the investigation's journal records contain structured `finding` records with root cause titles, descriptions, and supporting observations — the same data that appears in the [AWS DevOps Agent web app](https://docs.aws.amazon.com/devopsagent/latest/userguide/about-aws-devops-agent-what-is-a-devops-agent-web-app.html).

The architecture uses a single EventBridge rule to capture all three lifecycle events and route them to a Lambda function. For completed investigations, the function retrieves the findings from the DevOps Agent journal records API using the `recordType` filter. It then formats an [Adaptive Card](https://adaptivecards.io/) and posts it to Microsoft Teams through a Power Automate webhook.

```
AWS DevOps Agent Investigation
       │
       ├── Investigation Created ──────┐
       ├── Investigation In Progress ──┤── EventBridge Rule
       └── Investigation Completed ────┘        │
                                                ▼
                                        Lambda Notifier
                                          │ GET task details
                                          │ POST list findings (on completion)
                                          │ Format Adaptive Card
                                          ▼
                                    Power Automate → Microsoft Teams
```

## Prerequisites

Before deploying this solution, you need:

- An AWS account with [AWS DevOps Agent](https://aws.amazon.com/devops-agent/) enabled and an existing [Agent Space](https://docs.aws.amazon.com/devopsagent/latest/userguide/about-aws-devops-agent-what-are-devops-agent-spaces.html) configured with at least one [AWS account association](https://docs.aws.amazon.com/devopsagent/latest/userguide/configuring-capabilities-for-aws-devops-agent.html)
- A Microsoft Teams channel where you have permissions to add workflows
- [AWS CLI](https://aws.amazon.com/cli/) v2 with configured credentials and permissions to deploy CloudFormation stacks with IAM resources

## Step 1: Create a webhook workflow in Microsoft Teams

You need a Power Automate webhook URL that accepts HTTP POST requests and posts Adaptive Cards to your Teams channel.

1. Open Microsoft Teams and navigate to the channel where you want to receive notifications.
2. Click the **⋯** (More options) menu on the channel, then select **Workflows**.
3. Search for and select the template called **Post to a channel when a webhook request is received**.
4. Review the flow — it should show your selected channel as the destination. Click **Add workflow**.
5. Teams displays the webhook URL and a setup summary:

> **How to run this workflow after setup**
> This automated workflow starts when a message is sent to the webhook link provided above.
> - The message must include either an adaptive card or message card formatted payload to show information or ask for input.
> - After the message is sent, Workflows automatically runs the steps you set up.
> - Only POST requests are accepted. The max payload is 256 KB.

6. Copy the webhook URL. It looks similar to:

```
https://<environment>.api.powerplatform.com:443/powerautomate/automations/direct/workflows/<workflow-id>/triggers/manual/paths/invoke?api-version=1&sp=...&sv=...&sig=...
```

7. Save this URL securely. You will pass it as the `TeamsWebhookUrl` parameter when deploying the CloudFormation stack.

> **Note:** The workflow URL contains a signature (`sig`) that authenticates incoming requests. Treat it as a secret — the CloudFormation template stores it in AWS Systems Manager Parameter Store with `NoEcho` enabled so it does not appear in stack outputs or console.

## Step 2: Deploy the CloudFormation stack

The template creates five resources:

| Resource | Type | Purpose |
|---|---|---|
| EventBridge Rule | `AWS::Events::Rule` | Captures `Investigation Created`, `In Progress`, and `Completed` events from `aws.aidevops` |
| Lambda Function | `AWS::Lambda::Function` | Enriches events with task details and findings, formats Adaptive Cards, posts to Teams |
| IAM Role | `AWS::IAM::Role` | Least-privilege permissions: `aidevops:GetBacklogTask`, `aidevops:ListExecutions`, `aidevops:ListJournalRecords`, and `ssm:GetParameter` |
| SSM Parameter | `AWS::SSM::Parameter` | Stores the Power Automate webhook URL (not visible in stack outputs) |
| Lambda Permission | `AWS::Lambda::Permission` | Allows EventBridge to invoke the Lambda function |

Deploy the stack:

```bash
aws cloudformation deploy \
  --template-file template.yaml \
  --stack-name devops-agent-teams-integration \
  --region us-east-1 \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    AgentSpaceId="<YOUR_AGENT_SPACE_ID>" \
    TeamsWebhookUrl="<YOUR_POWER_AUTOMATE_WORKFLOW_URL>"
```

The `AgentSpaceId` is the identifier of your existing DevOps Agent Space. You can find it in the [AWS DevOps Agent console](https://us-east-1.console.aws.amazon.com/aidevops/home) or by running:

```bash
aws cloudformation describe-stacks \
  --stack-name <YOUR_AGENTSPACE_STACK> \
  --query "Stacks[0].Outputs[?OutputKey=='AgentSpaceId'].OutputValue" \
  --output text --region us-east-1
```

## Step 3: Understanding the EventBridge event pattern

The EventBridge rule uses the following event pattern to capture all investigation lifecycle events. Note that these are native service events emitted directly by AWS DevOps Agent to the default event bus — they do not require CloudTrail to be enabled:

```json
{
  "source": ["aws.aidevops"],
  "detail-type": [
    "Investigation Created",
    "Investigation In Progress",
    "Investigation Completed"
  ]
}
```

Each event includes structured metadata with the `agent_space_id`, `task_id`, and `execution_id`, along with data fields for `status`, `priority`, `task_type`, and timestamps. The `Investigation Completed` event additionally includes a `summary_record_id` that references the investigation summary.

Here is an example of an `Investigation Completed` event:

```json
{
  "detail-type": "Investigation Completed",
  "source": "aws.aidevops",
  "detail": {
    "version": "1.0.0",
    "metadata": {
      "agent_space_id": "c9ef06ce-...",
      "task_id": "d52f5442-...",
      "execution_id": "exe-ops1-..."
    },
    "data": {
      "task_type": "INVESTIGATION",
      "priority": "HIGH",
      "status": "COMPLETED",
      "created_at": "2026-04-04T23:52:10.663Z",
      "updated_at": "2026-04-04T23:57:53.375Z",
      "summary_record_id": "dfd163bc-..."
    }
  }
}
```

## Step 4: How the Lambda function enriches the notification

When the Lambda function receives an event, it performs different actions based on the investigation status.

For `PENDING_START` and `IN_PROGRESS` events, the function calls the DevOps Agent API to retrieve the task title and details, then posts a status notification to Teams.

For `COMPLETED` events, the function additionally retrieves the investigation findings — the structured root cause analysis that DevOps Agent produces. It calls the `ListJournalRecords` API with `recordType: "finding"` to retrieve finding records. Each finding contains a `title`, `description`, and `finding_type` (such as `cause` for root causes). The function formats these into separate Adaptive Card containers with visual indicators:

- 🔴 **Root Cause** — for findings with `finding_type: "cause"`
- 🔍 **Finding** — for other finding types

Because the `aidevops` service model is not yet included in the version of boto3 bundled in the Lambda runtime, the function uses `botocore.auth.SigV4Auth` — which is available in the runtime — to sign HTTP requests directly against the DevOps Agent API endpoint (`dp.aidevops.<region>.api.aws`). When AWS updates boto3 in the Lambda runtime to include the `aidevops` service model, the code can be simplified to use `boto3.client("aidevops")`. The relevant API paths are:

- `GET /backlog/agent-space/{id}/tasks/{taskId}` — retrieve task details
- `POST /journal/agent-space/{id}/journalRecords` with body `{"executionId": "...", "recordType": "finding"}` — retrieve findings

## Step 5: Trigger the flow

With the stack deployed, any investigation in your Agent Space will automatically generate Teams notifications. You can trigger an investigation through any of the supported mechanisms:

- A [CloudWatch alarm](https://aws.amazon.com/cloudwatch/) action routed through an SNS-to-Lambda bridge that calls the DevOps Agent `CreateBacklogTask` API
- A [ServiceNow](https://docs.aws.amazon.com/devopsagent/latest/userguide/connecting-to-ticketing-and-chat-connecting-servicenow.html) or [PagerDuty](https://docs.aws.amazon.com/devopsagent/latest/userguide/connecting-to-ticketing-and-chat-connecting-pagerduty.html) integration
- A [webhook](https://docs.aws.amazon.com/devopsagent/latest/userguide/connecting-to-ticketing-and-chat-connecting-pagerduty.html) from your monitoring tools
- A manual investigation from the [DevOps Agent web app](https://docs.aws.amazon.com/devopsagent/latest/userguide/about-aws-devops-agent-what-is-a-devops-agent-web-app.html)

For this demonstration, I triggered a CloudWatch alarm that created an investigation through an SNS-to-Lambda bridge (described in a [previous post](https://github.com/aws-frankbpr/aws-devops-agent-demo)). The full sequence completed in under 6 minutes:

| Time | Event | Teams notification |
|---|---|---|
| T+0s | `Investigation Created` | 🆕 Investigation started — task ID, priority, type |
| T+6s | `Investigation In Progress` | 🔄 Agent is actively investigating |
| T+5min | `Investigation Completed` | ✅ Root cause analysis with structured findings |

The completed notification includes the same root cause analysis visible in the DevOps Agent web app — each finding displayed in its own container with a bold title and description.

## How it works end to end

```
Application error
    → CloudWatch Alarm fires
        → SNS → Bridge Lambda → CreateBacklogTask
            → DevOps Agent creates investigation
                → EventBridge: "Investigation Created"
                    → Lambda → Teams 🆕
                → DevOps Agent begins analysis
                    → EventBridge: "Investigation In Progress"
                        → Lambda → Teams 🔄
                → DevOps Agent completes investigation
                    → EventBridge: "Investigation Completed"
                        → Lambda fetches findings → Teams ✅
```

## Cost

This integration uses five serverless resources with no idle costs. For a team running 50 investigations per month (150 Lambda invocations — three lifecycle events per investigation):

| Resource | Estimated monthly cost |
|---|---|
| [AWS Lambda](https://aws.amazon.com/lambda/pricing/) (150 invocations × ~1s × 256 MB) | < $0.01 |
| [Amazon EventBridge](https://aws.amazon.com/eventbridge/pricing/) (default bus rules) | $0.00 |
| [AWS Systems Manager Parameter Store](https://aws.amazon.com/systems-manager/pricing/) (standard parameter) | $0.00 |
| **Total integration cost** | **< $0.01/month** |

AWS DevOps Agent investigation time is billed separately based on the time the agent actively works on tasks. For pricing details, see the [AWS DevOps Agent pricing page](https://aws.amazon.com/devops-agent/pricing/). New customers can explore AWS DevOps Agent with a 2-month free trial.

## Cleanup

To remove all resources created by this solution:

```bash
aws cloudformation delete-stack \
  --stack-name devops-agent-teams-integration \
  --region us-east-1
```

## Conclusion

AWS DevOps Agent emits native Amazon EventBridge events for investigation lifecycle transitions — `Investigation Created`, `Investigation In Progress`, and `Investigation Completed` — enabling fully event-driven integrations without polling. By combining a single EventBridge rule with an AWS Lambda function that calls the DevOps Agent journal records API, you can deliver rich investigation notifications — including structured root cause analysis — to Microsoft Teams or any collaboration platform that accepts webhooks.

This pattern extends to other use cases: routing high-priority investigations to a dedicated escalation channel, creating Jira tickets when investigations complete, triggering automated remediation workflows based on specific finding types, or aggregating investigation metrics in a dashboard.

The complete CloudFormation template is available in the [GitHub repository](https://github.com/aws-frankbpr/devops-agent-msteams-integration-teams). To get started with AWS DevOps Agent, visit the [user guide](https://docs.aws.amazon.com/devopsagent/latest/userguide/) or access the [AWS DevOps Agent console](https://us-east-1.console.aws.amazon.com/aidevops/home) directly.

— Frank

---

**Tags:** AWS DevOps Agent, Amazon EventBridge, Microsoft Teams, Incident Response, Agentic AI, Serverless, AWS Lambda, Power Automate

**Related posts:**
- [AWS DevOps Agent helps you accelerate incident response and improve system reliability](https://aws.amazon.com/blogs/aws/aws-devops-agent-helps-you-accelerate-incident-response-and-improve-system-reliability-preview/)
- [Leverage Agentic AI for Autonomous Incident Response with AWS DevOps Agent](https://aws.amazon.com/blogs/devops/leverage-agentic-ai-for-autonomous-incident-response-with-aws-devops-agent/)
- [Best practices for deploying AWS DevOps Agent in production](https://aws.amazon.com/blogs/devops/best-practices-for-deploying-aws-devops-agent-in-production/)
