---
name: resolve-azure-ticket
description: Resolve an Azure resource-provisioning ticket end-to-end via Bicep. Use when the user pastes a ticket (resource type, requested RBAC roles, duration, purpose, estimated cost) and wants it reviewed, priced, planned, deployed, and verified. Drives everything from `az deployment group create` instead of the Azure portal.
---

# Resolve an Azure ticket

This skill provisions resources for the AI & Data team from **tickets**. Requests name a resource type, requested roles, duration, purpose, and an estimated cost. Drive everything through **Bicep** + `az`, not the portal.

Each ticket flows through four stages: **review → plan → apply → verify**. Do not skip stages. Do not write Bicep until the user explicitly approves the plan.

**Tooling:** Prefer the **Azure MCP server** tools (configured in `.mcp.json`) for all Azure reads/writes — identity lookups, resource queries, role assignments, deployments, verification. Fall back to the **`az` CLI** only when no MCP tool covers the operation or the MCP server is unavailable/unapproved. The `az` commands shown below are the fallback form.

## 0. Load operator identity (first use only)

The operator's identity and authority live in `.claude/.azure-user.json` (gitignored). On the first ticket — when that file is **missing or empty** — bootstrap it from the signed-in `az` session, then read it on every subsequent run instead of re-querying.

```bash
# only when .claude/.azure-user.json is absent or empty
ACCOUNT=$(az account show -o json)
USER=$(az ad signed-in-user show -o json)
OID=$(echo "$USER" | jq -r .id)
ROLES=$(az role assignment list --assignee "$OID" --all --include-inherited \
          -o json --query "[].{role:roleDefinitionName, scope:scope}")

jq -n --argjson account "$ACCOUNT" --argjson user "$USER" --argjson roles "$ROLES" '{
  name:          $user.displayName,
  upn:           $user.userPrincipalName,
  object_id:     $user.id,
  tenant_id:     $account.tenantId,
  subscription:  { name: $account.name, id: $account.id },
  authority:     $roles
}' > .claude/.azure-user.json
```

Use `subscription.id`, `tenant_id`, and `authority` from this file for scopes and approval decisions. Note: the operator may hold `Owner` and thus *can* grant anything — the review stage (§1) is the real guardrail, so apply least privilege regardless of what they are technically able to grant.

## 1. Review the ticket for correctness

**Always ask for these two before producing a plan, even if the ticket omits them:**

- **Requester's email** — the UPN of the person who will receive the role (the assignment principal). Resolve it to an object ID with `az ad user show --id <email> --query id -o tsv`.
- **Resource group** — the target RG the resource and/or role assignment will live in.

Don't proceed to §3 (plan) until both are known.

Check these dimensions and surface concerns before doing anything else:

- **Roles**: Are the requested RBAC roles appropriate, minimal, and non-overlapping? Flag overly broad roles (e.g., `Owner`, `Contributor` at subscription scope) when a narrower role would do. Flag combinations that enable privilege escalation (e.g., `User Access Administrator` + anything).
- **Duration**: Is it bounded? If the user wants an end-date, the assignment should be eligible/time-bound, not permanent.
- **Cost realism**: The cost figure in the ticket is the *requester's estimate* and is often wrong. Always verify with a fresh price lookup (see §2).
- **Abuse / risk surface**: For each resource type, call out what *could* run up cost or be misused — e.g., ML workspace allows creating GPU compute, Storage allows unlimited egress, a VM with public IP can be co-opted. Recommend guardrails (quotas, budget alerts, no-public-IP, SKU restrictions).

Even though the operator holds Owner and *can* grant anything, this review is the real guardrail — apply least privilege regardless.

Output the review as a short bulleted list: ✅ OK items, ⚠️ concerns, ❌ blockers.

## 2. Verify price with a web search

The ticket's price estimate is not trusted. Before producing a plan, use `WebSearch` (and `WebFetch` against `azure.microsoft.com/en-us/pricing/...` when helpful) to look up the current price for:

- The specific resource SKU / tier requested.
- The region (default to the team's region if known; otherwise ask).
- Any compute SKU mentioned (VM size, ML compute instance type, etc.).

Report the looked-up price next to the ticket's claimed price, and recompute the total. If the ticket's estimate is materially off (>20%), flag it.

## 3. Produce a plan

After review + price check, write a short plan covering:

- Resources to create (Bicep resource types, names).
- Role assignments (principal, role, scope, duration).
- Guardrails to include (budget alert, tag policy, SKU restriction, auto-shutdown, etc.).
- Verification steps you will run after deploy.

**Wait for explicit user approval before generating Bicep.**

## 4. Write Bicep & deploy

Standard commands:

```bash
az bicep build --file main.bicep              # compile + lint
az deployment group what-if \                 # preview changes (the plan equivalent)
  --resource-group <rg> \
  --template-file main.bicep \
  --parameters @main.bicepparam
az deployment group create \                  # apply
  --resource-group <rg> \
  --template-file main.bicep \
  --parameters @main.bicepparam
```

Conventions:

- Author `.bicep` templates with a `main.bicepparam` parameter file per ticket. Pin the `targetScope` explicitly (`resourceGroup` / `subscription`).
- Keep one folder per ticket under `tickets/<ticket-id>/` (its own `main.bicep` + `main.bicepparam`) so each request is isolated and can be torn down cleanly when the duration expires.
- Tag every resource with at least: `ticket_id`, `requester`, `expires_on`, `purpose` (set a shared `tags` object and spread it onto each resource).
- Time-bound role assignments via PIM: use `Microsoft.Authorization/roleEligibilityScheduleRequests` (eligible, time-bound) when the duration is finite, **not** a plain `Microsoft.Authorization/roleAssignments` (permanent). Generate the assignment `name` as a deterministic `guid()` of principal+role+scope.
- Always include a `Microsoft.Consumption/budgets` resource (resource-group or subscription scope) sized to the verified cost estimate × ~2, with email alerts (notifications) at 50/80/100%.

## 5. Verify the resource is up

After `az deployment group create` succeeds, confirm the resource is actually healthy — do not trust that deployment-succeeded == resource-working. Use `az` CLI:

```bash
az resource show --ids <id> --query "properties.provisioningState"
az role assignment list --assignee <principal> --scope <scope>
```

For ML workspaces, additionally check the workspace endpoint responds and the requester can list compute targets. Report status back to the user.

## Destroying expired tickets

When a ticket's `expires_on` passes, tear down the ticket's resources. Bicep has no `destroy` command, so either delete the resource group (`az group delete --name <rg>`) when the ticket owns a dedicated RG, or delete the specific resources/role assignments by ID (`az resource delete --ids <id>`, `az role assignment delete --ids <id>`, and cancel/remove any PIM eligibility schedule). Do not let role assignments outlive their duration.

> Note: Bicep deployments are not stateful like Terraform — `what-if` shows drift but there is no state file to reconcile. Track what each ticket created via its `tickets/<ticket-id>/` folder and the resource tags.
