# Enterprise-Integrated Manufacturing Quality Inspector

Agentic AI Powered Manufacturing Component Quality Inspector built with FastAPI,
LangGraph, LangChain AWS Bedrock, and configurable enterprise REST calls.

AWS is used only for Bedrock inference. Inspection results are sent directly to
enterprise systems:

- MES for part disposition, line action, and batch action
- ERP for inspection quality records and COPQ
- ServiceNow for NCR/escalation tickets when required
- Supplier quality portals for supplier-facing quality cases and corrective
  action visibility

See [docs/high-level-architecture.md](docs/high-level-architecture.md) for the
agent workflow and high-level architecture.

## Setup

```powershell
python -m pip install -e ".[dev]"
Copy-Item .env.example .env
```

Set the Bedrock and enterprise environment variables in `.env` or your shell.
The app automatically reads `.env` from the project folder when it starts.
`.env.example` is only a template. The app uses AWS credentials from the
normal AWS credential chain, and also accepts `aws_access_key_id` /
`aws_secret_access_key` in `.env` for local development.

To save inspection results to PostgreSQL, set `QI_DATABASE_URL` in `.env`:

```powershell
QI_DATABASE_URL=postgresql://postgres:your_password@localhost:5432/quality_inspector
```

The app creates these tables automatically on the first successful inspection:

- `public.inspection_results`
- `public.inspection_defects`
- `public.inspection_enterprise_integrations`
- `public.bedrock_interactions`

## S3 Image Input And Audit Storage

The app can read inspection images from S3 and can upload local inspection
images to an S3 audit prefix before the inspection workflow runs. Configure S3
separately from Bedrock so the image bucket can stay in `ap-southeast-2` even
when Bedrock uses another region:

```powershell
QI_S3_REGION=ap-southeast-2
QI_S3_INPUT_PREFIX=s3://bucket-next-sample/QualityInspector/
QI_S3_AUDIT_PREFIX=s3://bucket-next-sample/AuditQI/
```

Use a full S3 URI in `image_url`:

```json
{
  "component_id": "COMP-100042",
  "image_url": "s3://bucket-next-sample/QualityInspector/part.jpg"
}
```

Or, when `QI_S3_INPUT_PREFIX` is configured, use a plain object name:

```json
{
  "component_id": "COMP-100042",
  "image_url": "part.jpg"
}
```

Browser-selected local files, server-local image paths, and CLI `--image-file`
inputs are uploaded to:

```text
s3://bucket-next-sample/AuditQI/{trace_id}/{filename}
```

The API response includes `image_audit_s3_uri` when an audit upload occurs.
If you type a path into the UI, that path must be readable by the FastAPI
server process. For a normal desktop browser upload, use the `Local Image File`
picker in the UI.

## Run API

```powershell
python -m uvicorn quality_inspector.api:create_app --factory --reload
```

Or on Windows PowerShell:

```powershell
.\scripts\run_api.ps1
```

The launcher chooses a Claude Sonnet 4.5 Bedrock inference profile for the
configured AWS region. To force a known region/model pair:

```powershell
.\scripts\run_api.ps1 -Region "us-east-1" -ModelId "us.anthropic.claude-sonnet-4-5-20250929-v1:0"
```

Endpoints:

- `GET /health`
- `GET /debug/bedrock`
- `POST /debug/bedrock/probe`
- `POST /inspect`
- `GET /ui`

`GET /health` includes the active Bedrock `region`, `model_id`, and
`model_id_candidates` fallback list.
`GET /debug/bedrock` also includes the loaded module paths and `langchain-aws`
version, which helps confirm the running server picked up the latest code.
`POST /debug/bedrock/probe` performs a tiny live Bedrock `Converse` request
against the configured model candidates and reports which ID works.

## Business Demo UI

Open the React dashboard after starting the API:

```text
http://127.0.0.1:8000/ui
```

If you start on a different port, use that port instead, for example:

```text
http://127.0.0.1:8001/ui
```

The UI calls the same `/inspect`, `/health`, and `/debug/bedrock` endpoints as
Swagger, but presents the inspection workflow, agent outputs, decision, NCR
summary, QC lead notifications, supplier portal dispatch, COPQ impact, and
enterprise integration status in a business-friendly dashboard.

## View Saved Inspection Data In PgAdmin4

Open Query Tool on the `quality_inspector` database and run:

```sql
SELECT trace_id, component_id, workflow_status, confidence_score, created_at
FROM public.inspection_results
ORDER BY created_at DESC;
```

View defects detected by Bedrock:

```sql
SELECT r.component_id, d.defect_type, d.location, d.confidence
FROM public.inspection_defects d
JOIN public.inspection_results r
  ON r.trace_id = d.inspection_trace_id
ORDER BY r.created_at DESC, d.defect_index;
```

View agent-stage Bedrock outputs:

```sql
SELECT inspection_trace_id, stage, response_model, success, response_payload, created_at
FROM public.bedrock_interactions
ORDER BY created_at DESC;
```

## Bedrock Model Troubleshooting

If Bedrock returns `The provided model identifier is invalid`, probe the model
IDs directly against your AWS account and source region:

```powershell
python .\scripts\probe_bedrock_model.py --region us-east-1
python .\scripts\probe_bedrock_model.py --region ap-south-1
```

Or, if the API is running:

```powershell
Invoke-RestMethod -Method Post http://127.0.0.1:8000/debug/bedrock/probe
```

The script discovers visible Anthropic Claude model/profile IDs, performs a tiny
live `Converse` request for each candidate, and prints which one succeeds. Use
an `OK` value as `AWS_BEDROCK_MODEL_ID`.

If you copied `.env.example` before the model update, replace any old
`anthropic.claude-3-5-sonnet-20241022-v2:0` value in your local `.env` or shell.

## Run CLI

```powershell
python -m quality_inspector inspect --input samples/inspection_input.json
python -m quality_inspector inspect --input samples/inspection_input.json --image-file part.jpg
```

## Test

```powershell
python -m pytest
```

The test suite uses fake model and enterprise clients. It does not call Bedrock,
MES, ERP, ServiceNow, or supplier quality portals.
