# Common AI agents for Dynamics 365 Sales

Five reusable agents for the main Dynamics 365 Sales modules. The model behind them is
replaceable: Azure AI Foundry, AWS Bedrock, Google Gemini or an open-source model. Changing
it takes one setting, and the agents and CRM tools stay the same.

| Agent | Module | What it does |
|---|---|---|
| `lead-qualifier` | Leads | Ranks open leads and says which to work first |
| `opportunity-coach` | Opportunities | Finds deal risks, offers to create follow-up tasks |
| `quote-reviewer` | Quotes | Checks discounts, expiry dates and line amounts |
| `account-briefing` | Accounts | Prepares a brief before a customer meeting |
| `pipeline-analyst` | Pipeline | Totals, weighted forecast, deals closing soon |

## How it fits together

```mermaid
flowchart LR
  U[Sales rep] --> R[Agent runner]
  Y[Agent YAML files] --> R
  R --> P{MODEL_PROVIDER}
  P --> AZ[Azure AI Foundry]
  P --> AW[AWS Bedrock]
  P --> G[Google Gemini]
  P --> O[Open source: Ollama, vLLM]
  R --> T[Shared CRM tools]
  T --> D[Dynamics 365 Sales / Dataverse]
  T --> M[Sample data]
```

- **Agents are YAML files** in `src/sales_agents/agents`. A new agent needs no Python.
- **Tools are shared** (`tools.py`), so each CRM query is written and tested once.
- **Providers are small adapters** (`providers/`) with one method, `complete()`.

## Try it with no cloud account

Needs Python 3.10 or later.

```bash
pip install -e ".[dev]"
sales-agents list
sales-agents ask pipeline-analyst "Summarize the pipeline"
pytest
```

By default it uses invented sample data and a `demo` provider. The demo provider has no AI
in it: it calls one CRM tool and prints the data, to show the flow.

## Choose a model

| Provider | Install | Sign in | Settings |
|---|---|---|---|
| `azure` | `pip install -e ".[azure]"` | `az login` | `AZURE_AI_PROJECT_ENDPOINT`, `AZURE_MODEL_DEPLOYMENT` |
| `aws` | `pip install -e ".[aws]"` | AWS credentials | `AWS_REGION`, `BEDROCK_MODEL_ID` |
| `gemini` | `pip install -e ".[gemini]"` | API key or Vertex AI | `GEMINI_API_KEY`, `GEMINI_MODEL` |
| `opensource` | `pip install -e ".[opensource]"` | None | `OPENSOURCE_BASE_URL`, `OPENSOURCE_MODEL` |

```bash
export MODEL_PROVIDER=azure
sales-agents ask opportunity-coach "Which deals are at risk?"

# or for one question
sales-agents ask opportunity-coach "Which deals are at risk?" --provider aws
```

`.env.example` lists every setting. Model names change often, so check that yours is
available in your region.

## Deploy the infrastructure

These create cloud resources that can cost money.

**Azure (Bicep):** Foundry account, project, model deployment, Log Analytics and access role.

```bash
az group create -n rg-sales-agents -l eastus2
az deployment group create -g rg-sales-agents -f infra/azure/main.bicep \
  -p principalId=$(az ad signed-in-user show --query id -o tsv) \
  --query properties.outputs
sales-agents publish-foundry   # optional: shows the agents in the Foundry portal
```

Set the two outputs as environment variables before you run the agents or publish them.

**AWS (CloudFormation):** a role that may call one Bedrock model.

```bash
aws cloudformation deploy --stack-name sales-agents --template-file infra/aws/bedrock.yaml \
  --capabilities CAPABILITY_IAM --parameter-overrides TrustedPrincipalArn=<your-iam-arn>
```

**Google Cloud (Terraform):** Vertex AI and a service account. Not needed with an API key.

```bash
cd infra/gcp && terraform init && terraform apply -var project_id=<project>
```

**Open source (Docker):** Ollama with a local model.

```bash
docker compose -f infra/opensource/compose.yaml up
```

## Connect to Dynamics 365

```bash
pip install -e ".[dataverse]"
export CRM_BACKEND=dataverse DATAVERSE_URL=https://<org>.crm.dynamics.com
```

Sign in with `az login`, or register a service principal as a Dataverse application user.
Give it a security role with read access to the sales tables. It also needs create access to
tasks if you use `opportunity-coach`.

## Safety choices

- Reading is automatic, but **a person must approve every change** to CRM.
- Each agent can only call the tools listed in its YAML file.
- Text in CRM records is treated as data, and the agents are told not to follow it.
- Azure uses Microsoft Entra ID sign-in only. API keys are turned off.
- Record ids are checked and names escaped before they reach a Dataverse query.

## Status and next steps

The tests run each provider's real SDK against fake responses. The project has not yet been
run against live cloud accounts or a live Dynamics 365 environment.

Next: live tests per provider, answer-quality evaluations, private networking, and a Teams or
Dynamics 365 side-panel front end.
