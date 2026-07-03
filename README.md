Secure Azure Landing Zone — Bicep IaC + GitHub Actions CI/CD

Deploys a production-grade secure Azure environment using Microsoft Bicep (Infrastructure as Code) with a fully automated GitHub Actions CI/CD pipeline.

Every push to main automatically validates and deploys the infrastructure to Azure.


🏗️ Architecture

GitHub Push → GitHub Actions → Validate Bicep → Deploy to Azure
                                                       │
                                          ┌────────────┼────────────┐
                                          ▼            ▼            ▼
                                    Key Vault      VNet + NSG    Storage
                                   (RBAC + ACL)  (Deny-All)   (Encrypted)


🔐 Security Features

ResourceSecurity ControlNetwork Security GroupDeny-All inbound by default, HTTPS-only allowedStorage AccountTLS 1.2 minimum, public blob access disabled, encryption enforcedKey VaultRBAC authorization, network ACL deny, soft delete enabledVirtual NetworkPrivate endpoint policies enabled on subnetGitHub ActionsService principal with scoped contributor RBAC, secrets stored securely


🛠️ Tech Stack


Bicep — Azure-native IaC (cleaner than ARM templates)
Azure CLI — local deployment and validation
GitHub Actions — CI/CD pipeline (Validate → Deploy)
Azure Service Principal — secure authentication for automation
Azure Key Vault — secrets management with RBAC
Azure Storage — encrypted blob storage
Azure VNet + NSG — network isolation and security rules



📂 Project Structure

secure-azure-landing-zone/
├── .github/
│   └── workflows/
│       └── deploy.yml          # GitHub Actions CI/CD pipeline
├── bicep/
│   ├── main.bicep              # All Azure resources defined in Bicep
│   └── parameters.dev.json     # Environment parameters
└── README.md


🚀 How It Works

CI/CD Pipeline (deploy.yml)

Two-stage pipeline triggered on every push to main:


Validate — runs az deployment group validate to catch errors before deployment
Deploy — runs az deployment group create to apply infrastructure changes


yamlValidate Bicep (25s) ──► Deploy to Azure (1m 2s) ──► ✅ Success

Resources Deployed


krithik-dev-nsg — Network Security Group
krithik-dev-vnet — Virtual Network (10.0.0.0/16)
krithikdevstor001 — Storage Account (encrypted, TLS 1.2)
krithik-dev-kv — Key Vault (RBAC + network deny)



⚙️ Setup & Deployment

Prerequisites


Azure CLI installed
Azure subscription
GitHub repository with Actions enabled


1. Create Azure service principal

bashaz ad sp create-for-rbac \
  --name "github-actions-deployer" \
  --role contributor \
  --scopes /subscriptions/<YOUR_SUBSCRIPTION_ID> \
  --sdk-auth

2. Add GitHub secret

Go to Settings → Secrets → Actions → New secret


Name: AZURE_CREDENTIALS
Value: paste the JSON output from step 1


3. Update parameters

Edit bicep/parameters.dev.json with your values:

json{
  "parameters": {
    "environment": { "value": "dev" },
    "location":    { "value": "centralindia" },
    "prefix":      { "value": "yourname" }
  }
}

4. Push to main

bashgit push origin main

Pipeline triggers automatically. Watch it run under the Actions tab.

5. Deploy locally (optional)

bashaz group create --name rg-secure-landing-zone --location centralindia

az deployment group create \
  --resource-group rg-secure-landing-zone \
  --template-file bicep/main.bicep \
  --parameters bicep/parameters.dev.json


📊 Pipeline Results

StageDurationStatusValidate Bicep25s✅ PassedDeploy to Azure1m 2s✅ Passed


🔑 Key Concepts Demonstrated


Infrastructure as Code — entire environment defined in version-controlled Bicep files
Security by default — deny-all NSG, encrypted storage, Key Vault network isolation
CI/CD automation — zero manual deployment, GitHub push triggers full pipeline
Least privilege — service principal scoped to subscription with contributor role only
Parameterized templates — same code deploys to dev/staging/prod by changing parameters

<img width="1326" height="497" alt="image" src="https://github.com/user-attachments/assets/35b294c2-c61a-4e21-8266-ab8138c1cf00" />




<img width="1316" height="656" alt="Screenshot 2026-07-03 091337" src="https://github.com/user-attachments/assets/bacb01ab-52be-4e2b-bf0d-4a4018ab5966" />


Author

Krithik Kotian — IT Executive | Cloud Engineer | DevOps Enthusiast

🔗 LinkedIn | GitHub
