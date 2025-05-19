This guide explains how to set up your environment and tools for deploying updates to Karabast.

## AWS Access
You must have admin access on the AWS account to be able to do these operations. Reach out to the project leads for details.

## Tools Installation
Install the following tools on your system:
- Node and npm utility
- Docker, typically via [Docker Desktop](https://docs.docker.com/desktop/setup/install/windows-install/) on Windows
- [AWS CLI](https://docs.aws.amazon.com/cli/latest/userguide/getting-started-install.html)
- CDK CLI: `npm install -g aws-cdk` to install it globally

## Repos
Clone the [forceteki](https://github.com/SWU-Karabast/forceteki) and [forceteki-infra](https://github.com/SWU-Karabast/forceteki-infra) repos.

**IMPORTANT**: both repos must be in the same folder and the forceteki repo must be in a folder named "forceteki" so that the tools in the infra repo can find it.