# Repo Initiative

Central repository initiative managing multiple division repositories.

## Structure

Each division has its own independent GitHub repository with separate:
- Git history
- Branches and workflows
- GitHub workflows and configuration
- Worktrees and branches

### Divisions

- **Marketing** (`/marketing`) - Marketing division repository
- **Sales** (`/sales`) - Sales division repository

## Adding New Divisions

To add a new division (e.g., Finance):

1. Create a new folder: `mkdir finance`
2. Initialize as git repo: `cd finance && git init`
3. Add README and initial commit
4. Update this file with the new division entry

