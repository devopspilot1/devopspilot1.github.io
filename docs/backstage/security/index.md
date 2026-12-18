---
title: "Backstage Security and Platform Best Practices"
description: "Apply enterprise security, governance, reliability and developer experience practices when operating Backstage."
---

# Backstage Security and Platform Best Practices

[← Back to Backstage](../index.md)

---


A local demo is not a production deployment. Before exposing Backstage to engineering teams, design identity, permissions, data access, availability and operational ownership.

## Security and production checklist

1. **Authentication:** Integrate the organisation's identity provider and validate callback URLs and identity mapping.
2. **Authorization:** Configure permission policies for catalog visibility and sensitive Scaffolder actions. Test with multiple roles.
3. **Secrets:** Use a secret manager or protected runtime variables. Never commit tokens, OAuth secrets, database passwords or signing keys.
4. **GitHub:** Prefer a GitHub App with minimal permissions. Separate read-only catalog access from repository-creation privileges.
5. **Kubernetes:** Use read-only service accounts for visibility. Keep mutations behind reviewed GitOps workflows.
6. **Database:** Use a supported production database such as managed PostgreSQL with backups, encryption and restore tests.
7. **Network:** Terminate TLS, restrict backend access and avoid exposing internal APIs unnecessarily.
8. **Plugins:** Review provenance, maintenance, permissions, dependencies and upgrade compatibility.
9. **Audit:** Log privileged actions without logging credentials or sensitive payloads.
10. **Recovery:** Test backup restoration, upgrade rollback and disaster recovery.

## Platform engineering best practices

- Treat the platform as a product with a roadmap, user research and support model.
- Start with one high-friction developer workflow and measure the result.
- Keep catalog ownership accurate and define metadata standards.
- Offer a paved road plus an escape hatch for valid exceptions.
- Keep source systems authoritative; do not duplicate all operational data in Backstage.
- Track onboarding time, time to first deployment, self-service completion and workflow failure rate.
- Assign an owner to every plugin and integration.

## Common anti-patterns

Avoid building a portal with no working self-service workflows, installing plugins without owners, forcing one path on every team, trusting stale catalog data or granting broad credentials for convenience.

!!! danger "Least privilege"
    Do not give Backstage cluster-admin or organisation-wide GitHub credentials by default. Split identities by capability and environment.


---

## 🧠 Quick Quiz

<quiz>
1. What is a Golden Path?
   - [x] A supported repeatable workflow for a common developer task
   - [ ] A Kubernetes node pool
   - [ ] A cloud provider
2. Where should service documentation be maintained?
   - [x] Alongside the service source where practical
   - [ ] Only in a secret store
   - [ ] In Terraform state
3. What is the safest approach for infrastructure changes?
   - [ ] Unrestricted apply from a portal form
   - [x] Reviewed IaC changes with least-privilege automation
   - [ ] Shared administrator credentials
</quiz>

---

### 📝 Want More Practice?

Try the [Backstage 20-question practice quiz](../../quiz/index.md).

{% include-markdown ".partials/subscribe-guides.md" %}
