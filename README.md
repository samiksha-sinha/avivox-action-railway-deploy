# Railway Deploy

A GitHub Action for deploying a Railway service to either a production environment or a preview environment tied to a pull request.

## Features

- **Production deployment** to a specified Railway environment
- **Preview deployment** for pull requests using a dedicated preview environment name
- **Automatic PR comment** with the deployed preview URL
- **Optional cleanup** for preview environments after deployment
- **Deployment tagging** via `DEPLOY_TAG=production` or `DEPLOY_TAG=preview`
- **URL output** from Railway variables for downstream workflow use
- **Future TypeScript action layout** using `using: "node24"` and `main: "dist/index.cjs"`

## Usage

Add this action to your GitHub workflow:

```yaml
name: Deploy to Railway

on:
  pull_request:
    types: [opened, synchronize, reopened]
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      contents: read
      pull-requests: write

    steps:
      - uses: actions/checkout@v4

      - name: Deploy to Railway
        id: deploy
        uses: abhisin98/avivox-action-railway-deploy@v1
        with:
          api-token: ${{ secrets.RAILWAY_API_TOKEN }}
          project-id: ${{ secrets.RAILWAY_PROJECT_ID }}
          environment-id: ${{ secrets.RAILWAY_ENVIRONMENT_ID }}
          service-id: ${{ secrets.RAILWAY_SERVICE_ID }}
          preview: ${{ github.event_name == 'pull_request' }}
          pr-number: ${{ github.event.pull_request.number || github.event.number }}
          github-token: ${{ secrets.GITHUB_TOKEN }}

      - name: Show deployed URL
        run: echo "Deployment URL: ${{ steps.deploy.outputs.url }}"
```

## Inputs

| Input | Description | Default | Required |
|-------|-------------|---------|----------|
| `api-token` | Railway API token for authentication | - | Yes |
| `project-id` | Railway project ID where the service is located | - | Yes |
| `environment-id` | Railway environment ID to deploy to when `preview=false` | - | Yes |
| `service-id` | Railway service ID to deploy | - | Yes |
| `preview` | Whether to deploy to a preview environment (`true`/`false`) | `false` | No |
| `pr-number` | Pull request number for preview deployments. Required when `preview=true` | - | No |
| `github-token` | GitHub token for PR comment updates | `${{ github.token }}` | No |
| `cleanup-preview` | Whether to delete the preview environment after deployment | `false` | No |

## Outputs

| Output | Description |
|--------|-------------|
| `url` | The deployed service URL for the selected environment |

Example output:

```yaml
url: https://your-service.up.railway.app
```

## Environment Behavior

When `preview=true`, the action creates or uses this environment name:

```text
preview-<pr-number>
```

When `preview=false`, it deploys to the environment specified by `environment-id`.

## How It Works

1. **Validate Inputs**: Checks that preview mode includes a valid PR number.
2. **Resolve Environment**: Chooses the preview environment or production environment.
3. **Create Preview Environment**: If preview mode is enabled and cleanup is off, it creates the Railway environment if necessary.
4. **Deploy**: Runs `railway up --ci` for the selected project, environment, and service.
5. **Tag Deployment**: Sets `DEPLOY_TAG=preview` or `DEPLOY_TAG=production`.
6. **Get URL**: Reads the public Railway domain from service variables and exposes it as `steps.<id>.outputs.url`.
7. **Comment on PR**: Updates a PR comment with the preview URL when preview mode is active.
8. **Cleanup**: Optionally deletes the preview environment when `cleanup-preview=true`.

## File Structure

```text
src/
├── index.ts        # Main TypeScript entry point
├── inputs.ts       # Input parsing and validation
├── github.ts       # GitHub API helpers for PR comments
├── railway.ts      # Railway CLI helpers and deployment logic
├── utils.ts        # Shared helper functions
└── types.ts        # TypeScript interfaces and type definitions
```

> The current repository still uses a composite action definition in `action.yml`, but the planned TypeScript migration keeps the same inputs and outputs while switching to `runs: using: "node24"` and `main: "dist/index.cjs"`.

## Installation

### Prerequisites

- Node.js 24 or later
- Railway CLI available in the GitHub Actions environment
- A Railway API token with access to the project and service

### Setup

1. Install dependencies:
   ```bash
   npm install
   ```

2. Build the action:
   ```bash
   npm run build
   ```

3. When you make changes in this repo:
   ```bash
   git add .
   git commit -m "fix: update railway deployment action"
   git push origin main
   ```
4. Then create a new tag for consumers:

   ```bash
   git tag v1
   git push origin v1
   ```

5. Then update the consuming repo workflow to the new tag:

   ```yaml
   - uses: abhisin98/avivox-action-railway-deploy@v1
   ```

## Development

### Build
```bash
npm run build
```

### Lint
```bash
npm run lint
```

### Type Check
```bash
npm run type-check
```

### Test
```bash
npm run test
```

### Clean
```bash
npm run clean
```

## Versioning

Use semantic version tags like:

- `v1`
- `v1.0.0`

This keeps the action repo versioned separately from the app repos that consume it.

## Notes

- `preview=true` requires `pr-number` to be present
- Preview deployments create a Railway environment named `preview-<pr-number>`
- The action updates the same PR comment instead of creating duplicate preview comments
- `cleanup-preview=true` removes the preview environment after deployment
- The action contract remains stable while the runtime evolves from a composite action toward the Node 24 TypeScript build

## License

MIT