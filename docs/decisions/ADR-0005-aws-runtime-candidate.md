# ADR-0005: Evaluate ECS on Fargate before EKS

- **Status:** Accepted
- **Date:** 2026-10-30

## Context

Pulse needs a way to run the Spring Boot API and background worker in AWS. The project also has a learning objective, but cloud cost and operational complexity must remain controlled.

## Decision

Use Amazon ECS with AWS Fargate as the initial container runtime, subject to cost review before provisioning. Use separate API and worker services so they can scale independently. Use ECR for images and CloudWatch for operational telemetry.

Do not select EKS for the first deployment unless a concrete Kubernetes requirement or explicit learning objective outweighs its additional operational burden.

## Consequences

Positive:
- Managed container orchestration without operating a Kubernetes control plane.
- Separate scaling policies for API and worker roles.
- Natural integration with other AWS services.

Negative:
- Fargate task, networking, load balancer, logging, and data-service charges still apply.
- Some infrastructure flexibility differs from self-managed EC2/EKS.
- Cost estimates and teardown discipline are mandatory, especially for always-on resources.

## Constraints

- No AWS resource is provisioned as part of this ADR.
- Estimate costs before deployment.
- Configure budgets/alerts and remove temporary resources.
- Keep secrets out of source control.
- Use least-privilege task roles.
- Review network architecture, backups, TLS, logging, and restore procedures before production.

## Revisit when

A measured cost, portability, orchestration, scheduling, or operational requirement shows that another runtime is a better fit.