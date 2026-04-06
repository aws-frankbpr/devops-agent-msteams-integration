# Lleva el estado y los hallazgos de las investigaciones de AWS DevOps Agent directamente a Microsoft Teams

por Frank Poma | 05 ABR 2026 | en DevOps, Cloud Operations, Agentic AI

Cuando [AWS DevOps Agent](https://aws.amazon.com/devops-agent/) investiga un incidente de producción, el root cause analysis y las recomendaciones de mitigación que produce solo son valiosos si llegan a las personas correctas en el momento adecuado. AWS DevOps Agent incluye integraciones nativas con [Slack](https://docs.aws.amazon.com/devopsagent/latest/userguide/connecting-to-ticketing-and-chat-connecting-slack.html), [ServiceNow](https://docs.aws.amazon.com/devopsagent/latest/userguide/connecting-to-ticketing-and-chat-connecting-servicenow.html) y [PagerDuty](https://docs.aws.amazon.com/devopsagent/latest/userguide/connecting-to-ticketing-and-chat-connecting-pagerduty.html) para la coordinación de incidentes. Sin embargo, muchas organizaciones estandarizan Microsoft Teams como su plataforma principal de colaboración y necesitan que los hallazgos de las investigaciones se entreguen allí.

En este artículo muestro cómo construir una integración completamente event-driven que envía notificaciones del ciclo de vida de las investigaciones de [AWS DevOps Agent](https://aws.amazon.com/devops-agent/) — creada, en progreso y completada con root cause analysis — a un canal de Microsoft Teams usando [Amazon EventBridge](https://aws.amazon.com/eventbridge/), [AWS Lambda](https://aws.amazon.com/lambda/) y [Microsoft Power Automate](https://powerautomate.microsoft.com/). La solución completa se despliega como un único stack de [AWS CloudFormation](https://aws.amazon.com/cloudformation/) con cinco recursos.

## Descripción de la solución

AWS DevOps Agent emite eventos nativos de [Amazon EventBridge](https://aws.amazon.com/eventbridge/) para cada etapa del ciclo de vida de una investigación. Son eventos emitidos directamente por el servicio — distintos de los eventos de API call de [AWS CloudTrail](https://aws.amazon.com/cloudtrail/) — con el source `aws.aidevops` y detail types específicos para cada transición de estado:

| Event detail-type | Status | Cuándo se emite |
|---|---|---|
| `Investigation Created` | `PENDING_START` | Se crea un nuevo backlog task de investigación |
| `Investigation In Progress` | `IN_PROGRESS` | El agente comienza su análisis autónomo |
| `Investigation Completed` | `COMPLETED` | El agente finaliza con root cause y findings |

El evento `Investigation Completed` incluye un campo `summary_record_id`, y los journal records de la investigación contienen registros estructurados de tipo `finding` con títulos de root cause, descripciones y observaciones de soporte — los mismos datos que aparecen en la [AWS DevOps Agent web app](https://docs.aws.amazon.com/devopsagent/latest/userguide/about-aws-devops-agent-what-is-a-devops-agent-web-app.html).

La arquitectura usa una única EventBridge rule para capturar los tres eventos del ciclo de vida y enrutarlos a una función Lambda. Para investigaciones completadas, la función obtiene los findings de la API de journal records de DevOps Agent usando el filtro `recordType`. Luego formatea una [Adaptive Card](https://adaptivecards.io/) y la envía a Microsoft Teams a través de un webhook de Power Automate.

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

## Requisitos previos

Antes de desplegar esta solución, necesitas:

- Una cuenta de AWS con [AWS DevOps Agent](https://aws.amazon.com/devops-agent/) habilitado y un [Agent Space](https://docs.aws.amazon.com/devopsagent/latest/userguide/about-aws-devops-agent-what-are-devops-agent-spaces.html) existente configurado con al menos una [asociación de cuenta AWS](https://docs.aws.amazon.com/devopsagent/latest/userguide/configuring-capabilities-for-aws-devops-agent.html)
- Un canal de Microsoft Teams donde tengas permisos para agregar workflows
- [AWS CLI](https://aws.amazon.com/cli/) v2 con credenciales configuradas y permisos para desplegar stacks de CloudFormation con recursos IAM

## Paso 1: Crear un webhook workflow en Microsoft Teams

Necesitas una URL de webhook de Power Automate que acepte solicitudes HTTP POST y publique Adaptive Cards en tu canal de Teams.

1. Abre Microsoft Teams y navega al canal donde deseas recibir las notificaciones.
2. Haz clic en el menú **⋯** (Más opciones) del canal y selecciona **Workflows**.
3. Busca y selecciona la plantilla llamada **Post to a channel when a webhook request is received**.
4. Revisa el flujo — debería mostrar tu canal seleccionado como destino. Haz clic en **Add workflow**.
5. Teams muestra la URL del webhook y un resumen de configuración:

> **How to run this workflow after setup**
> This automated workflow starts when a message is sent to the webhook link provided above.
> - The message must include either an adaptive card or message card formatted payload to show information or ask for input.
> - After the message is sent, Workflows automatically runs the steps you set up.
> - Only POST requests are accepted. The max payload is 256 KB.

6. Copia la URL del webhook. Se ve similar a:

```
https://<environment>.api.powerplatform.com:443/powerautomate/automations/direct/workflows/<workflow-id>/triggers/manual/paths/invoke?api-version=1&sp=...&sv=...&sig=...
```

7. Guarda esta URL de forma segura. La pasarás como el parámetro `TeamsWebhookUrl` al desplegar el stack de CloudFormation.

> **Nota:** La URL del workflow contiene una firma (`sig`) que autentica las solicitudes entrantes. Trátala como un secreto — el template de CloudFormation la almacena en AWS Systems Manager Parameter Store con `NoEcho` habilitado para que no aparezca en los outputs del stack ni en la consola.

## Paso 2: Desplegar el stack de CloudFormation

El template crea cinco recursos:

| Recurso | Tipo | Propósito |
|---|---|---|
| EventBridge Rule | `AWS::Events::Rule` | Captura eventos `Investigation Created`, `In Progress` y `Completed` de `aws.aidevops` |
| Lambda Function | `AWS::Lambda::Function` | Enriquece eventos con detalles del task y findings, formatea Adaptive Cards, publica en Teams |
| IAM Role | `AWS::IAM::Role` | Permisos de mínimo privilegio: `aidevops:GetBacklogTask`, `aidevops:ListExecutions`, `aidevops:ListJournalRecords` y `ssm:GetParameter` |
| SSM Parameter | `AWS::SSM::Parameter` | Almacena la URL del webhook de Power Automate (no visible en los outputs del stack) |
| Lambda Permission | `AWS::Lambda::Permission` | Permite a EventBridge invocar la función Lambda |

Despliega el stack:

```bash
aws cloudformation deploy \
  --template-file template.yaml \
  --stack-name devops-agent-teams-integration \
  --region us-east-1 \
  --capabilities CAPABILITY_NAMED_IAM \
  --parameter-overrides \
    AgentSpaceId="<TU_AGENT_SPACE_ID>" \
    TeamsWebhookUrl="<TU_URL_DE_POWER_AUTOMATE>"
```

El `AgentSpaceId` es el identificador de tu DevOps Agent Space existente. Puedes encontrarlo en la [consola de AWS DevOps Agent](https://us-east-1.console.aws.amazon.com/aidevops/home) o ejecutando:

```bash
aws cloudformation describe-stacks \
  --stack-name <TU_STACK_DE_AGENTSPACE> \
  --query "Stacks[0].Outputs[?OutputKey=='AgentSpaceId'].OutputValue" \
  --output text --region us-east-1
```

## Paso 3: El event pattern de EventBridge

La EventBridge rule usa el siguiente event pattern para capturar todos los eventos del ciclo de vida de las investigaciones. Estos son eventos nativos del servicio emitidos directamente por AWS DevOps Agent al default event bus — no requieren que CloudTrail esté habilitado:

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

Cada evento incluye metadata estructurada con el `agent_space_id`, `task_id` y `execution_id`, junto con campos de datos para `status`, `priority`, `task_type` y timestamps. El evento `Investigation Completed` adicionalmente incluye un `summary_record_id` que referencia el resumen de la investigación.

Este es un ejemplo de un evento `Investigation Completed`:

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

## Paso 4: Cómo la función Lambda enriquece la notificación

Cuando la función Lambda recibe un evento, ejecuta diferentes acciones según el estado de la investigación.

Para eventos `PENDING_START` e `IN_PROGRESS`, la función llama a la API de DevOps Agent para obtener el título y los detalles del task, y luego publica una notificación de estado en Teams.

Para eventos `COMPLETED`, la función adicionalmente obtiene los findings de la investigación — el root cause analysis estructurado que DevOps Agent produce. Llama a la API `ListJournalRecords` con `recordType: "finding"` para obtener los registros de findings. Cada finding contiene un `title`, `description` y `finding_type` (como `cause` para root causes). La función los formatea en contenedores separados de Adaptive Card con indicadores visuales:

- 🔴 **Root Cause** — para findings con `finding_type: "cause"`
- 🔍 **Finding** — para otros tipos de findings

Dado que el service model de `aidevops` aún no está incluido en la versión de boto3 empaquetada en el Lambda runtime, la función usa `botocore.auth.SigV4Auth` — que sí está disponible en el runtime — para firmar solicitudes HTTP directamente contra el endpoint de la API de DevOps Agent (`dp.aidevops.<region>.api.aws`). Cuando AWS actualice boto3 en el Lambda runtime para incluir el service model de `aidevops`, el código se podrá simplificar a `boto3.client("aidevops")`. Los paths relevantes de la API son:

- `GET /backlog/agent-space/{id}/tasks/{taskId}` — obtener detalles del task
- `POST /journal/agent-space/{id}/journalRecords` con body `{"executionId": "...", "recordType": "finding"}` — obtener findings

## Paso 5: Disparar el flujo

Con el stack desplegado, cualquier investigación en tu Agent Space generará automáticamente notificaciones en Teams. Puedes disparar una investigación a través de cualquiera de los mecanismos soportados:

- Una alarm action de [Amazon CloudWatch](https://aws.amazon.com/cloudwatch/) enrutada a través de un puente SNS-to-Lambda que llama a la API `CreateBacklogTask` de DevOps Agent
- Una integración con [ServiceNow](https://docs.aws.amazon.com/devopsagent/latest/userguide/connecting-to-ticketing-and-chat-connecting-servicenow.html) o [PagerDuty](https://docs.aws.amazon.com/devopsagent/latest/userguide/connecting-to-ticketing-and-chat-connecting-pagerduty.html)
- Un [webhook](https://docs.aws.amazon.com/devopsagent/latest/userguide/connecting-to-ticketing-and-chat-connecting-pagerduty.html) desde tus herramientas de monitoreo
- Una investigación manual desde la [DevOps Agent web app](https://docs.aws.amazon.com/devopsagent/latest/userguide/about-aws-devops-agent-what-is-a-devops-agent-web-app.html)

Para esta demostración, disparé una alarma de CloudWatch que creó una investigación a través de un puente SNS-to-Lambda (descrito en un [artículo anterior](https://github.com/aws-frankbpr/aws-devops-agent-demo)). La secuencia completa se ejecutó en menos de 6 minutos:

| Tiempo | Evento | Notificación en Teams |
|---|---|---|
| T+0s | `Investigation Created` | 🆕 Investigación iniciada — task ID, prioridad, tipo |
| T+6s | `Investigation In Progress` | 🔄 El agente está investigando activamente |
| T+5min | `Investigation Completed` | ✅ Root cause analysis con findings estructurados |

La notificación de completado incluye el mismo root cause analysis visible en la DevOps Agent web app — cada finding mostrado en su propio contenedor con título en negrita y descripción.

## Flujo de extremo a extremo

```
Error en la aplicación
    → CloudWatch Alarm se dispara
        → SNS → Bridge Lambda → CreateBacklogTask
            → DevOps Agent crea la investigación
                → EventBridge: "Investigation Created"
                    → Lambda → Teams 🆕
                → DevOps Agent comienza el análisis
                    → EventBridge: "Investigation In Progress"
                        → Lambda → Teams 🔄
                → DevOps Agent completa la investigación
                    → EventBridge: "Investigation Completed"
                        → Lambda obtiene findings → Teams ✅
```

## Costos

Esta integración usa cinco recursos serverless sin costos en reposo. Para un equipo que ejecuta 50 investigaciones por mes (150 invocaciones de Lambda — tres eventos del ciclo de vida por investigación):

| Recurso | Costo mensual estimado |
|---|---|
| [AWS Lambda](https://aws.amazon.com/lambda/pricing/) (150 invocaciones × ~1s × 256 MB) | < $0.01 |
| [Amazon EventBridge](https://aws.amazon.com/eventbridge/pricing/) (reglas en el default bus) | $0.00 |
| [AWS Systems Manager Parameter Store](https://aws.amazon.com/systems-manager/pricing/) (standard parameter) | $0.00 |
| **Costo total de la integración** | **< $0.01/mes** |

El tiempo de investigación de AWS DevOps Agent se factura por separado según el tiempo que el agente trabaja activamente en las tareas. Para más detalles de precios, consulta la [página de precios de AWS DevOps Agent](https://aws.amazon.com/devops-agent/pricing/). Los nuevos clientes pueden explorar AWS DevOps Agent con una prueba gratuita de 2 meses.

## Limpieza

Para eliminar todos los recursos creados por esta solución:

```bash
aws cloudformation delete-stack \
  --stack-name devops-agent-teams-integration \
  --region us-east-1
```

## Conclusión

AWS DevOps Agent emite eventos nativos de Amazon EventBridge para las transiciones del ciclo de vida de las investigaciones — `Investigation Created`, `Investigation In Progress` e `Investigation Completed` — habilitando integraciones completamente event-driven sin necesidad de polling. Al combinar una única EventBridge rule con una función AWS Lambda que llama a la API de journal records de DevOps Agent, puedes entregar notificaciones ricas de investigación — incluyendo root cause analysis estructurado — a Microsoft Teams o cualquier plataforma de colaboración que acepte webhooks.

Este patrón se extiende a otros casos de uso: enrutar investigaciones de alta prioridad a un canal de escalamiento dedicado, crear tickets en Jira cuando las investigaciones se completen, disparar workflows de remediación automatizada basados en tipos específicos de findings, o agregar métricas de investigación en un dashboard.

El template completo de CloudFormation está disponible en el [repositorio de GitHub](https://github.com/aws-frankbpr/devops-agent-msteams-integration-teams). Para comenzar con AWS DevOps Agent, visita la [guía de usuario](https://docs.aws.amazon.com/devopsagent/latest/userguide/) o accede directamente a la [consola de AWS DevOps Agent](https://us-east-1.console.aws.amazon.com/aidevops/home).

— Frank

---

**Tags:** AWS DevOps Agent, Amazon EventBridge, Microsoft Teams, Incident Response, Agentic AI, Serverless, AWS Lambda, Power Automate

**Artículos relacionados:**
- [AWS DevOps Agent helps you accelerate incident response and improve system reliability](https://aws.amazon.com/blogs/aws/aws-devops-agent-helps-you-accelerate-incident-response-and-improve-system-reliability-preview/)
- [Leverage Agentic AI for Autonomous Incident Response with AWS DevOps Agent](https://aws.amazon.com/blogs/devops/leverage-agentic-ai-for-autonomous-incident-response-with-aws-devops-agent/)
- [Best practices for deploying AWS DevOps Agent in production](https://aws.amazon.com/blogs/devops/best-practices-for-deploying-aws-devops-agent-in-production/)
