# AI-IaC Guardrails — Review 2 Pro Prototype

A polished React/Vite frontend prototype for the capstone **AI-Powered Infrastructure-as-Code with Policy-as-Code Guardrails**.

## Improvements over the basic prototype
- Fixed collapsible sidebar with working navigation
- Dashboard KPI cards and pipeline visualization
- Deployment history with filters and expanded columns
- Policy Guardrails table with IDs, categories, severity, status and violation counts
- Checkov Security Scan with findings and coverage
- Drift Detection with resource-level drift table
- Cost Optimization dashboard
- Interactive AI Assistant demo chat
- Audit Logs with traceability table
- Settings page
- Responsive layout and demo toast actions

## Prototype flow
Terraform Validate → Terraform Plan → OPA/Conftest → Checkov → Deployment Gate → AWS

AI suggestions are advisory and must pass all validation, policy and security gates before a real deployment.

## Run
```bash
npm install
npm run dev
```

This is a Review-2 UI prototype. Terraform, OPA/Conftest, Checkov, AWS and AI operations use realistic demo data rather than a production backend.
