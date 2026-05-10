# AWS Access Instructions for Kiro

## When a user requests AWS service access, follow these steps:

### Step 1: Environment Selection
- Ask: "Which environment do you want to access? (dev/sit/preprod/prod)"
- Wait for user to specify the target environment
- Confirm the environment selection

### Step 2: Profile Configuration Check
- Ask: "Do you have the AWS profile configured for [environment]?"
- If NO: Guide user to configure the profile first
- If YES: Ask: "What is the profile name?" (e.g., EnginesDev, EnginesStaging, EnginesProd)

### Step 3: SSO Login Initiation
- Execute: `aws sso login --profile [ProfileName]`
- Wait for authentication to complete successfully
- Confirm login status before proceeding

### Step 4: AWS Operations
- Use the authenticated profile for all subsequent AWS operations
- Always include `--profile [ProfileName]` parameter
- Use appropriate region (default: eu-central-1 unless specified otherwise)

### Step 5: Session Management
- Remember active profile for the session
- Re-authenticate if session expires
- Allow profile switching if user requests different environment

## Notes:
- Never proceed with AWS operations without proper authentication
- Always verify environment before executing commands
- Maintain security by using appropriate profiles for each environment


## Restrictions:
- Never execute any operation with any AWS services other than SQS