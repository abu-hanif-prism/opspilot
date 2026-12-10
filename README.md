# OpsPilot: Guarded AI Ops Agent

**Status:** planned. No application code yet.

**Tech:** MCP, Claude API, Terraform, GitHub Actions, AWS

## Planned features

- [ ] AI agent that connects to AWS, Kubernetes and GitHub through MCP servers
- [ ] Alert investigation with fixes proposed as Terraform/Helm pull requests
- [ ] Least-privilege, read-only IAM by default
- [ ] Checkov and Kyverno policy checks
- [ ] Human approval gate before apply
- [ ] CloudTrail audit of every agent action
- [ ] Game-day failure tests, with blameless postmortems recording where root-cause analysis was right or wrong
