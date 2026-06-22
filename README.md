# Databricks Asset Bundles (DABs) CI/CD Pipeline

This repository implements a production-ready CI/CD lifecycle for Databricks projects using Databricks Asset Bundles (DABs) and Azure DevOps.

## Architecture Overview

- **3 Environments**: Dev, UAT, Prod
- **Branching Strategy**: Feature → Dev → UAT → Prod
- **Infrastructure**: Databricks Asset Bundles with modularized configuration
- **CI/CD Platform**: Azure DevOps with multi-stage pipelines
- **Variable Management**: Environment-specific configs with secrets

## Repository Structure

```
.
├── databricks.yml                 # Root DABs configuration
├── resources/
│   ├── jobs/                      # Job definitions
│   ├── pipelines/                 # Delta Live Tables pipelines
│   ├── clusters/                  # Cluster configurations
│   └── queries/                   # SQL queries
├── includes/
│   ├── base.yml                   # Base configuration
│   ├── dev.yml                    # Dev environment overrides
│   ├── uat.yml                    # UAT environment overrides
│   └── prod.yml                   # Prod environment overrides
├── azure-pipelines/
│   ├── deploy.yml                 # Main deployment pipeline
│   └── variable-groups/           # Azure DevOps variable groups
├── .databricks-workspace/         # Developer Git folders
│   ├── developers/
│   │   ├── developer1/
│   │   ├── developer2/
│   │   └── ...
│   └── shared/
└── docs/
    ├── DEVELOPER_SETUP.md         # Developer onboarding
    ├── DEPLOYMENT_GUIDE.md        # Deployment procedures
    └── ARCHITECTURE.md            # System architecture
```

## Quick Start

1. [Developer Setup](./docs/DEVELOPER_SETUP.md)
2. [Deployment Guide](./docs/DEPLOYMENT_GUIDE.md)
3. [Architecture Details](./docs/ARCHITECTURE.md)

## Branches

- `main`: Production-ready release branch
- `prod`: Databricks Prod workspace deployment
- `uat`: Databricks UAT workspace deployment
- `dev`: Databricks Dev workspace deployment
- `feature/*`: Individual developer feature branches

## Requirements

- Databricks CLI 0.211.0+
- Azure DevOps organization with project
- Databricks workspaces (Dev, UAT, Prod)
- Azure DevOps service principal with Databricks PAT

