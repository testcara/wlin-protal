# Backstage Portal

Internal developer portal for our team.

## Quick Start

```bash
# 1. Clone the repository
git clone <repository-url>
cd wlin-protal

# 2. Set up environment variables
cp .env.example .env
# Edit .env and fill in your credentials

# 3. Install dependencies
yarn install

# 4. Start the app
yarn dev
```

## Environment Variables

Copy `.env.example` to `.env` and configure:

- `BACKEND_SECRET` - Random secret for backend auth
- `GITHUB_TOKEN` - GitHub Personal Access Token
- `JIRA_TOKEN` - Jira API Token
- `GITHUB_CLIENT_ID` - GitHub OAuth App Client ID
- `GITHUB_CLIENT_SECRET` - GitHub OAuth App Client Secret

See `.env.example` for details on how to generate these tokens.

## Features

- **Software Catalog** - Component and service discovery
- **TechDocs** - Documentation as code
- **Scaffolder** - Create new projects from templates
- **Jira Integration** - View Jira issues in component pages
- **GitHub Integration** - Pull requests, insights, and actions

## Project Structure

```
wlin-protal/
├── app-config.yaml          # Main configuration
├── packages/
│   ├── app/                 # Frontend application
│   └── backend/             # Backend services
├── catalog/                 # Entity definitions
└── examples/                # Example templates and entities
```

## Development

```bash
# Start development server
yarn dev

# Run tests
yarn test

# Lint code
yarn lint

# Build for production
yarn build
```

## Documentation

- [Backstage Documentation](https://backstage.io/docs)
- [Jira Plugin](https://github.com/testcara/backstage-jira-plugin)
