---
title: "JFrog Terraform Providers: Xray Security Policies, License Policies, and Watches"
description: "Use the JFrog Xray Terraform provider to manage security and license policies, rules, actions, and watches."
---

# JFrog Terraform Providers: Xray Security Policies, License Policies, and Watches

← [JFrog Terraform Providers Overview](../index.md)

JFrog Xray analyses packages and build dependencies for security vulnerabilities, license risks, and other policy conditions. The Xray Terraform provider lets teams manage supported policies and watches as code.

!!! warning "Xray access and prerequisites"
    JFrog's integration documentation lists a valid Pro or Enterprise licence, Platform Admin privileges, and an installed/available Xray instance as prerequisites for the Xray provider capabilities described there. Confirm your Cloud plan and service entitlements first.

## 1. What can the Xray provider manage?

The `jfrog/xray` provider supports resources including:

- Security policies and rules.
- License policies and rules.
- Watches that associate policies with selected resources.
- Ignore rules and supported Xray configuration.

The exact resource names and fields depend on the provider version. Use the [Xray Registry documentation](https://registry.terraform.io/providers/jfrog/xray/latest/docs) as the schema reference.

## 2. Configure the provider

Declare the Xray provider:

```hcl
terraform {
  required_providers {
    xray = {
      source  = "jfrog/xray"
      version = "~> 3.1"
    }
  }
}

provider "xray" {
  # Reads JFROG_URL / XRAY_URL and JFROG_ACCESS_TOKEN / XRAY_ACCESS_TOKEN
  # from the environment where supported.
}
```

Check the current provider version and authentication options before using this example.

## 3. Create a security policy

The official Xray provider sample demonstrates a security policy with a high-severity criterion and actions such as failing a build and blocking downloads.

Illustrative configuration:

```hcl
resource "xray_security_policy" "high_severity" {
  name        = "block-high-severity"
  description = "Fail builds for high severity findings"
  type        = "security"

  rule {
    name     = "high-severity-rule"
    priority = 1

    criteria {
      min_severity = "High"
    }

    actions {
      webhooks = []
      mails    = ["security@example.com"]

      fail_build                        = true
      notify_watch_recipients           = true
      notify_deployer                   = true
      block_release_bundle_distribution = true
      create_ticket_enabled             = false

      block_download {
        unscanned = true
        active    = true
      }
    }
  }
}
```

This follows the structure in JFrog's official provider sample. Adapt recipients, severity, action support, and policy behaviour to your organisation. The example email is a placeholder.

## 4. Create a license policy

A license policy can define allowed or disallowed licences and the action taken when a package violates the policy. JFrog's official sample uses the `xray_license_policy` resource.

Use the current Registry schema to decide whether to allow, warn, or fail builds for license conditions. Do not copy a sample allowlist without review from your legal and open-source compliance teams.

## 5. Connect policies to resources with watches

A policy defines what should be detected and what action should be taken. A watch associates policies with selected resources, such as repositories or builds.

Typical workflow:

1. Enable Xray indexing for repositories where supported.
2. Define security and license policies.
3. Create a watch.
4. Assign the intended repositories/resources to that watch.
5. Associate the policies with the watch.
6. Test using a non-production repository and known test artifacts.
7. Review build and scan results before enforcing blocking actions.

The exact watch schema is version-specific; follow the Xray provider's resource documentation and sample configuration.

## 6. Apply safely

```bash
terraform init
terraform fmt -recursive
terraform validate
terraform plan -out=xray.tfplan
```

Review policy criteria and actions carefully. A policy that fails builds or blocks downloads can interrupt software delivery. Apply to a test watch first, validate the results, and then expand scope.

```bash
terraform apply xray.tfplan
```

## 7. Governance recommendations

- Start with audit/notification behaviour before enabling blocking actions.
- Use a reviewed license allowlist and exception process.
- Limit who can change policy severity and bypass rules.
- Keep test and production watches separate.
- Record why a policy exists and which teams own it.
- Review ignore rules periodically; avoid permanent broad exceptions.
- Monitor provider drift and Xray policy changes.

## Hands-on exercises

1. Create a security policy for high-severity findings.
2. Create a license policy using your organisation's approved licence list.
3. Enable Xray indexing on a test Docker repository.
4. Attach the policy to a watch that targets only the test repository.
5. Test the policy before enabling build-failure or download-blocking actions.

## Next

Continue with [JFrog CI/CD and Terraform registry workflows](../ci-cd-registry/index.md).

---

{% include-markdown ".partials/subscribe.md" %}
