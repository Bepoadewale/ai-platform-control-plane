# Roadmap

## Delivered

- [x] Governed API: signed identity, tenant/RBAC, OPA, immutable plans, independent approval,
  idempotency, audit, TTL, destruction, and restart recovery.
- [x] Cloud-first delivery: durable worker → scoped GitHub App PR → Argo ApplicationSet → private
  EKS workload → observed ready/failure/prune.
- [x] AWS reference environment: Terraform VPC/EKS/RDS/ECR/Secrets/IAM, GitHub OIDC apply, IRSA,
  External Secrets, observability, HA pod-loss, bounded load, alert, health rollback, and teardown.

## Next

The remaining cloud improvements are deliberately scoped in
[Production Evolution](docs/production-evolution.md). They are not implied by the completed pilot.

## Proposed next evidence stages

These stages are future work; the existing single-account AWS pilot remains the executed boundary.

1. Publish a concise evidence map linking the existing deployment, rollback, pod recovery and teardown records.
2. Define a workload and reliability objective; measure throughput, latency percentiles and errors under a repeatable load.
3. Interrupt a worker during an active deployment and verify the durable job record and actual side effects, including duplicate execution.
4. Restore persistent state in a clean environment and record observed data loss and recovery time, followed by scoped teardown and cost reconciliation.
5. Add trusted TLS, workload identity, least privilege and network checks in focused slices. Extend to self-hosted Kubernetes only after the first recovery story is evidenced; Azure is optional and separately scoped.

Cloud tests require the existing dedicated-account, budget, reviewed-plan and deployment controls. Do not claim disaster recovery, enterprise identity or a production service from a roadmap or local fixture.
