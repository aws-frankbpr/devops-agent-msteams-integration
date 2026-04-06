# AWS DevOps Agent → Microsoft Teams Integration

Event-driven integration that sends investigation lifecycle notifications from AWS DevOps Agent to Microsoft Teams. Uses native EventBridge events — no polling, no CloudTrail dependency.

## Architecture

```
AWS DevOps Agent Investigation
       │
       ├── Investigation Created ──────┐
       ├── Investigation In Progress ──┤── EventBridge Rule
       └── Investigation Completed ────┘        │
                                                ▼
                                        Lambda Notifier
                                          │ GET task details
                                          │ POST list findings
                                          │ Format Adaptive Card
                                          ▼
                                    Power Automate → Microsoft Teams
```

## What you see in Teams

- 🆕 **Investigation Created** — task ID, type, priority
- 🔄 **Investigation In Progress** — agent is actively analyzing
- ✅ **Investigation Completed** — structured root cause analysis with findings

## Resources (5)

| Resource | Type | Purpose |
|---|---|---|
| EventBridge Rule | `devops-agent-teams-lifecycle` | Captures all investigation lifecycle events |
| Lambda Function | `devops-agent-teams-notifier` | Enriches events, formats Adaptive Cards, posts to Teams |
| IAM Role | `devops-agent-teams-notifier-role` | Least-privilege: DevOps Agent read + SSM read |
| SSM Parameter | `/devops-agent-teams/webhook-url` | Stores Power Automate webhook URL |
| Lambda Permission | | Allows EventBridge to invoke Lambda |

## Deploy

```bash
aws cloudformation deploy \
  --template-file template.yaml \
  --stack-name devops-agent-teams-integration \
  --region us-east-1 \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    AgentSpaceId="<YOUR_AGENT_SPACE_ID>" \
    TeamsWebhookUrl="<YOUR_POWER_AUTOMATE_WEBHOOK_URL>"
```

## Cleanup

```bash
aws cloudformation delete-stack \
  --stack-name devops-agent-teams-integration \
  --region us-east-1
```
