# Terraform GitHub
The lab provisions a public repository and a branch protection rule for main.
Copy terraform.tfvars.example to terraform.tfvars and set github_owner.
Set GITHUB_TOKEN in the environment. The GraphQL branch resource requires additional read scopes.
Use terraform init, terraform fmt, terraform validate, terraform plan -out=lab.tfplan and terraform show lab.tfplan.
Review the plan before terraform apply lab.tfplan. Use terraform plan -detailed-exitcode to check drift.
Keep state and plans private. For existing infrastructure restore the original state or import the resources before applying.
