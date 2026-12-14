# Project File Layout

## Root-level Terraform configuration

- `main.tf` — Terraform and provider configuration.
- `backend.tf` — S3 remote state and DynamoDB state locking.
- `environment-vars.tf` — Root infrastructure input variables.
- `*-usage.tf` — Module calls connecting VPC, ALB, ASG, RDS and GitHub OIDC.
- `cloudwatch-dashboard.tf` — CloudWatch dashboard configuration.
- `console-imports.tf` — S3 bucket resource configuration.
- `outputs.tf` — Consolidated root outputs.

## Root-level learning examples

The following Terraform learning files are currently located in
the root module and are loaded with the main configuration:

- `conditional-demo.tf`
- `data-sources-demo.tf`
- `for-expression-demo.tf`
- `functions-demo.tf`
- `functions-outputs.tf`
- `locals-demo.tf`
- `outputs-demo.tf`
- `precedence-demo.tf`
- `sensitive-demo.tf`
- `validation-demo.tf`
- `variable-types-demo.tf`
- `workspace-demo.tf`

These are learning examples, not independent Terraform modules.

## modules/

- `vpc/` — Networking foundation.
- `alb/` — Application Load Balancer.
- `asg/` — Auto Scaling compute.
- `rds/` — Database infrastructure.
- `github-oidc/` — GitHub Actions identity federation.
- `app-instance/` — Deprecated historical module.
- `ec2/` — Deprecated historical module.

## Other directories

- `environments/` — Development and production variable files.
- `ansible/` — Ansible inventory and deployment playbooks.
- `packer/` — Packer image configuration.
- `templates/` — Provisioning templates.
- `tests/` — Native Terraform `.tftest.hcl` tests.
- `docs/` — Architecture diagrams and project documentation.
- `lab-shared/` — Disabled historical Terraform snippets.
- `.github/workflows/` — Terraform CI/CD workflow.
