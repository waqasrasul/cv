# AI development workspace

This folder documents the repository's multi-model workflow.

## Current model workflow
Claude can be invited to work on GitHub issues and pull requests by mentioning `@claude` in a comment, once the Claude GitHub App and Anthropic credential have been configured. The workflow is defined in `.github/workflows/claude.yml`.

## Intended collaboration pattern
1. Put one well-scoped task in a GitHub issue or pull request.
2. Include the relevant requirements, acceptance criteria and files.
3. Mention `@claude` in a comment to request implementation or review.
4. Claude works through the GitHub Action and proposes changes on a branch.
5. Review the diff and checks before merging. Keep `main` protected and do not merge automatically.

## Adding other models
Additional agents (for example OpenAI Codex) can be added as separate GitHub Actions workflows later. Each provider needs its own authentication and billing arrangement. Keep credentials in GitHub Actions secrets; never commit keys to the repository.

## Required one-time setup
A repository administrator must:
- Install/enable the official Claude GitHub App for this repository.
- Add an Actions secret named `ANTHROPIC_API_KEY` containing an Anthropic API key, or configure an alternative authentication method supported by the official action.
- Ensure GitHub Actions are enabled for the repository.

The workflow file can be present before these steps, but Claude will not run successfully until authentication and app permissions are configured.
