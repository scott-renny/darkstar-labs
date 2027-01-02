# CLD-01 — Four-cloud engineering foundations

**Ownership reconciliation — 2026-12-18:** Authoritative curriculum and lab procedures now live in DARKSTAR-LABS. Operational implementation and commissioning records remain in DARKSTAR-CLOUDS. [Original source at pinned commit](https://github.com/scott-renny/darkstar-clouds/blob/bd055946cbe294466d4b044a1a94200f25da14c1/multi-cloud/labs/CLD-01/README.md). No new execution or acceptance is implied.

Status: ready for workstation execution; not yet tested. Prerequisite: existing Floci commissioning. Run on primary Linux workstation and Windows endpoint; on Windows endpoint establish the existing SSH tunnel in a separate terminal. No live cloud credentials or resources.

## 1. Read-only inventory

Linux Mint (Bash):
```bash
for tool in git docker terraform tofu aws az gcloud oci python3 ansible; do
  printf '%s: ' "$tool"
  command -v "$tool" || true
done
```

Windows (PowerShell):
```powershell
Get-Command git,docker,terraform,tofu,aws,az,gcloud,oci,python,ansible -ErrorAction SilentlyContinue | Select-Object Name,Source
wsl --list --verbose
```

Record versions of installed tools, missing tools and OS. Do not install duplicate tools or change WSL until inventory is reviewed. Use official installation instructions for missing Terraform/OpenTofu; pin tested versions. Provider CLIs are installed only when needed.

## 2. Connectivity and capability inventory

On primary Linux workstation inspect running container names, image digests and published bindings using docker ps and docker inspect (select only non-sensitive fields). Confirm loopback-only bindings. On both clients check TCP connectivity to loopback ports 4500, 4566, 4577, 4588, 4599. TCP connectivity is not API acceptance. Review installed emulator documentation and operation inventories, recording advertised versus verified capabilities. Do not publish private addresses, environment dumps or credentials.

## 3. Terraform fundamentals (no cloud provider)

Create a fresh disposable working directory outside existing production state. Save the following as main.tf:
```hcl
terraform {
  required_version = ">= 1.4"
}

variable "lab_name" {
  type    = string
  default = "cld-01"
}

resource "terraform_data" "lab" {
  input = var.lab_name
}

output "lab_name" {
  value = terraform_data.lab.output
}
```

Run terraform fmt -check, terraform init, terraform validate, terraform plan -out=lab.tfplan. Inspect the plan; it must contain only terraform_data.lab. Run terraform apply lab.tfplan, terraform output, terraform state list, then terraform plan -detailed-exitcode (expect 0). Change lab_name using a variable override and inspect the plan; destroy using terraform destroy after reviewing the proposed deletion. Verify state is empty. Repeat in an independent directory on the other workstation. Never commit state or plan files. This built-in resource exercise does not require a cloud provider or external API.

## 4. Provider gate

Before any cloud provider plan/apply, verify exact installed emulator support, endpoint overrides including authentication endpoints, isolated dummy credentials, and network egress restrictions that prevent real cloud API calls. Provider downloads may be staged separately. Use independent state per exercise and provider. If a provider cannot be safely redirected, mark blocked and document the reason. Do not use real credentials as a workaround.

## Acceptance

- [ ] Tool inventory and versions recorded on both clients
- [ ] Existing local connectivity verified on both clients
- [ ] Installed service capability inventory recorded
- [ ] Terraform built-in lifecycle and no-change plan verified on both clients
- [ ] Provider endpoint safety gate documented for each of four providers
- [ ] Sanitized evidence and limitations committed

Learning targets: Terraform Associate workflow, HCL, state and lifecycle; A+ tooling; cloud fundamentals. Exact exam objective mapping remains pending official syllabus review. Next: CLD-02 storage, using existing commissioning evidence and new declarative tests.
