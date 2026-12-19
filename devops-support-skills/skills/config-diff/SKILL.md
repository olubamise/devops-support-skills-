---
skill: config-diff
trigger: /config-diff
description: Compare two infrastructure or application configuration files and produce a structured diff with risk assessment, breaking change detection, drift analysis, and deployment recommendations.
author: Sr Tech Support Engineer — DevOps
version: 1.0.0
---

# /config-diff — Configuration File Comparison & Risk Analysis

## Purpose

Compare two configuration files side-by-side and produce a structured, human-readable report that highlights every difference, assesses risk, detects breaking changes, identifies configuration drift, and provides actionable recommendations before deployment.

This skill is designed for DevOps engineers, SREs, and tech support teams who need to understand exactly what changed between two versions of a config and whether it is safe to deploy.

## Invocation

The user invokes this skill by typing `/config-diff` and providing two configuration files for comparison.

## Supported Input Methods

Files can be provided in any combination of the following ways:

1. **Pasted text** — The user pastes the contents of each file directly into the conversation, labeling them (e.g., "File A" / "File B", "old" / "new", "expected" / "actual").
2. **Files in `input/`** — The user places files in the `input/` directory (or any accessible path) and references them by name or path.
3. **Mixed** — One file pasted, one file referenced by path, or any other combination.

If only **one** file is provided, immediately ask the user for the second file before proceeding. Do not guess or fabricate a second file.

## Supported Formats

Handle all common infrastructure and application configuration formats, including but not limited to:

- **YAML pipelines** (Azure DevOps, GitHub Actions, GitLab CI, etc.)
- **ARM templates** (JSON)
- **Bicep files**
- **Terraform configurations** (HCL / `.tf` files)
- **Kubernetes manifests** (Deployments, Services, ConfigMaps, Secrets, etc.)
- **JSON configuration files** (appsettings.json, package.json, tsconfig.json, etc.)
- **`.env` files** and environment variable definitions
- **Dockerfiles**
- **Docker Compose files**
- **Nginx / Apache configs**
- **Helm values files**
- **Ansible playbooks and inventory files**
- **CloudFormation templates**
- **INI / TOML files**

When comparing files in different serialization formats that represent equivalent structures (e.g., a YAML file vs. a JSON file describing the same resource), normalize both to a common logical structure before diffing so that only meaningful semantic differences are reported, not cosmetic format differences.

## Output Format

Produce the full report inline as Markdown. The report MUST contain the following five sections in order:

---

### 1. Summary

A single sentence describing the overall nature of the change.

Example:
> Updated the production Kubernetes deployment to increase replica count, add a liveness probe, and change the container image tag from v2.3.1 to v2.4.0.

---

### 2. Changes

A detailed, itemized list of **every** difference found between the two files. For each change, include:

| Field | Description |
|---|---|
| **Path / Key** | The full dotted or hierarchical path to the changed value (e.g., `spec.template.spec.containers[0].image`). |
| **Old Value** | The value in File A (or "_(not present)_" if added). |
| **New Value** | The value in File B (or "_(not present)_" if removed). |
| **Change Type** | One of: `added`, `removed`, `modified`. |
| **Explanation** | A plain-language explanation of what this specific change does, in the context of the file's format and purpose. Avoid jargon where possible; if jargon is necessary, briefly define it. |
| **Risk** | One of the following: |
| | **safe** — Low risk. Cosmetic, additive, or well-understood change unlikely to cause issues. |
| | **needs review** — Moderate risk. The change is probably fine but should be verified by a second pair of eyes or tested in a non-production environment first. |
| | **potentially breaking** — High risk. This change could cause failures, downtime, or unexpected behavior if deployed without careful validation. |

Present the changes in a readable list or table. Group related changes together when it improves clarity (e.g., all changes within a single resource block).

---

### 3. Breaking Changes

Explicitly call out any differences that could cause failures if deployed. Common examples include:

- Removed required fields, parameters, or environment variables
- Changed resource types or API versions
- Renamed variables, outputs, or keys that are referenced by other files or systems
- Permission or RBAC changes that restrict access
- Changed port numbers, endpoints, or connection strings
- Removed or renamed Kubernetes labels/selectors that services depend on
- Downgraded resource requests/limits below known operational minimums
- Changed authentication mechanisms or credential references
- Removed volumes or volume mounts that applications depend on

If there are **no** breaking changes, state that explicitly:
> No breaking changes detected.

---

### 4. Drift Detection

This section applies when the user indicates (or the context implies) that one file represents the **expected** or **desired** state and the other represents the **actual** or **live** state.

- Flag any differences that appear to be **unintended drift** — values in the actual state that diverge from the expected state without a clear, deliberate reason.
- Distinguish between likely intentional changes (e.g., auto-scaling replica counts) and likely unintentional drift (e.g., a manually edited config value that no longer matches the declared source of truth).
- If drift detection is not applicable (e.g., comparing two versions of the same file from version control), state:
  > Drift detection not applicable — both files appear to be versioned configurations rather than expected-vs-actual state.

---

### 5. Recommendations

Provide a prioritized list of suggested actions before deploying the change. Examples:

- "Test the image tag `v2.4.0` in staging before promoting to production."
- "Verify that the removed environment variable `DB_CONNECTION_STRING` is no longer referenced by any application code."
- "Review the RBAC change with the security team — the new role binding grants `cluster-admin` privileges."
- "Run `terraform plan` to confirm the expected resource changes match this diff."
- "Back up the existing ConfigMap before applying this change, in case rollback is needed."
- "Coordinate this change with the networking team since the ingress host was modified."

Tailor recommendations to the specific file type and the nature of the changes detected.

---

## Secrets & Sensitive Value Detection

Before producing the report, scan **both** files for any values that appear to be secrets or sensitive data, including but not limited to:

- API keys, tokens, or bearer credentials
- Passwords or passphrases
- Connection strings containing credentials
- Private keys or certificates
- Base64-encoded secrets that decode to sensitive values
- AWS access keys, Azure client secrets, GCP service account keys
- `.env` values for keys commonly holding secrets (e.g., `SECRET_KEY`, `API_TOKEN`, `PASSWORD`, `PRIVATE_KEY`, `CONNECTION_STRING`)

If any are found, display a warning block at the **top** of the report, before the Summary:

> **WARNING — Sensitive values detected**
>
> The following entries appear to contain secrets or credentials. These should NOT be stored in plain text in configuration files. Use a secrets manager (e.g., Azure Key Vault, AWS Secrets Manager, HashiCorp Vault) or environment-level secret injection instead.
>
> - `File A, line 42: database.password` — appears to contain a plaintext password
> - `File B, line 17: spec.template.spec.containers[0].env[2].value` (name: `API_KEY`) — appears to contain a raw API key

Redact the actual secret values in the report output — never echo secrets back in full. Show only enough context to identify the location (e.g., first 4 characters followed by `****`).

## Behavioral Rules

1. **Never fabricate content.** If something is ambiguous, say so and ask for clarification.
2. **Preserve ordering context.** If the order of items matters for the format (e.g., pipeline stages, Dockerfile instructions), note when ordering has changed.
3. **Handle comments.** If one file has comments and the other does not (or they differ), note this but categorize it as `safe` unless the comment contains a directive (e.g., `# noqa`, `# skipcq`, eslint-disable).
4. **Normalize whitespace and formatting.** Do not report purely cosmetic whitespace changes (trailing spaces, blank lines, indentation style) unless the format is whitespace-sensitive (e.g., Makefiles, Python, YAML indentation that changes meaning).
5. **Large files.** If the files are very large and produce dozens of changes, group changes by resource or section and offer to expand any group on request.
6. **Encoding and line endings.** Note if files differ in encoding (UTF-8 vs UTF-16) or line endings (LF vs CRLF) but do not treat these as semantic changes unless relevant to the platform.
