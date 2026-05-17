# CEF GitHub Tracker Action

Reusable GitHub Action that sends PR, review, and push events to the [CEF Project Tazz](https://github.com/cef-ai/Project-Tazz-Execution-Log-Tracker) execution log tracker. One workflow file in any repo, no copy-paste of payload logic.

## Usage

The action has three sender paths:

- Vault mode: the action delegates to `Cef-Send-Event-Action`, which publishes `github_event` directly to a Vault AgentConnection with `@cef-ai/vault-sdk`. In this mode the payload is the raw GitHub event JSON from `GITHUB_EVENT_PATH`, with CEF metadata/secrets added at the top level.
- Central sender mode: the action posts the GitHub event to one CEF-owned HTTPS endpoint, and that service owns the wallet, Vault endpoints, scope, agent connection, and other shared credentials.
- Legacy mode: the action calls `cef-ai/Cef-Send-Event-Action@main` with the wallet/workspace/stream inputs supplied by the calling workflow.

With the default `sender_mode: auto`, central mode is used when `central_sender_url` has a value. Otherwise the delegated send action can use Vault mode when Vault env is configured, or legacy mode as a fallback. When Vault env is detected, the delegated payload is the same raw GitHub event body that the runner receives.

Inputs take precedence, but the action also reads inherited environment variables. That lets a consuming org define organization-level secrets/variables once, then map them into the job or workflow `env`.

Create `.github/workflows/cef-github-tracker.yaml` in your repo:

```yaml
name: CEF GitHub Tracker

on:
  pull_request:
    types: [opened, closed, reopened]
  pull_request_review:
    types: [submitted]
  push:
    branches: ['**']

jobs:
  send:
    runs-on: ubuntu-latest
    steps:
      - uses: cef-ai/cef-github-tracker-action@v1
        with:
          wallet_uri: ${{ secrets.WALLET_URI }}
          notion_api_key: ${{ secrets.NOTION_API_KEY }}
          github_token: ${{ secrets.GITHUB_TOKEN }}
          agent_service: '0x2bc3e8a0d6b12e660f519c74697f0929b9b815afc51544bdef08535a5d1c2d4f'
          workspace: '2199'
          stream: 'stream-fd9b5419'
          # Optional:
          wiki_check_branches: 'main,master'
          # ddc_base_url can also come from CEF_DDC_BASE_URL
```

### Org-level values

For a consuming org, define org-level secrets/variables and expose them to the job:

GitHub configuration variables are available through the `vars` context, not automatically as shell environment variables, so the workflow maps them under `env`.

```yaml
jobs:
  send:
    runs-on: ubuntu-latest
    env:
      WALLET_URI: ${{ secrets.WALLET_URI }}
      NOTION_API_KEY: ${{ secrets.NOTION_API_KEY }}
      GEMINI_API_KEY: ${{ secrets.GEMINI_API_KEY }}
      CEF_DDC_BASE_URL: ${{ vars.CEF_DDC_BASE_URL }}
      CEF_GAR_URL: ${{ vars.CEF_GAR_URL }}
      CEF_AGENT_SERVICE: ${{ vars.CEF_AGENT_SERVICE }}
      CEF_WORKSPACE: ${{ vars.CEF_WORKSPACE }}
      CEF_STREAM: ${{ vars.CEF_STREAM }}
    steps:
      - uses: cef-ai/cef-github-tracker-action@v1
        with:
          github_token: ${{ secrets.GITHUB_TOKEN }}
```

The action also accepts `CEF_*` aliases for secrets: `CEF_WALLET_URI`, `CEF_NOTION_API_KEY`, `CEF_GEMINI_API_KEY`, and `CEF_GITHUB_TOKEN`.

For Vault AgentConnection publishing, map these org-level values:

```yaml
env:
  CEF_GITHUB_TRACKER_SENDER_MODE: vault
  CEF_VAULT_URL: ${{ vars.CEF_VAULT_URL }}
  CEF_GAR_URL: ${{ vars.CEF_GAR_URL }}
  CEF_MARKETPLACE_URL: ${{ vars.CEF_MARKETPLACE_URL }}
  CEF_S3_GATEWAY_AUTH_INFO_URL: ${{ vars.CEF_S3_GATEWAY_AUTH_INFO_URL }}
  CEF_VAULT_SCOPE: ${{ vars.CEF_VAULT_SCOPE }}
  CEF_VAULT_AGENT_ID: ${{ vars.CEF_VAULT_AGENT_ID }}
  CEF_VAULT_WALLET_KEYSTORE_B64: ${{ secrets.CEF_VAULT_WALLET_KEYSTORE_B64 }}
  CEF_VAULT_WALLET_KEYSTORE_PASSWORD: ${{ secrets.CEF_VAULT_WALLET_KEYSTORE_PASSWORD }}
```

## Central sender rollout

To move existing repositories without changing their workflow YAML:

1. Deploy the CEF central sender service with the wallet keystore/passphrase, Vault/GAR/Marketplace URLs, scope, and agent alias configured as service-side secrets.
2. Set the `central_sender_url` default in `action.yml` to that HTTPS endpoint.
3. Release this action under the tag already used by deployed workflows, such as `v1`.

The central sender receives the event payload plus GitHub run metadata. The action sends the caller's `github_token` only as the HTTP bearer token so the central service can validate the repository/run against GitHub before signing and publishing to CEF. The token is removed from the JSON payload sent to the central endpoint.

## Required secrets

Central sender mode does not require every repository to define CEF wallet secrets. The wallet and CEF endpoint credentials belong in the central sender service.

Legacy mode still needs these caller workflow secrets:

| Secret | Description |
|--------|-------------|
| `WALLET_URI` | CEF wallet URI for DDC authentication |
| `NOTION_API_KEY` | Notion internal integration token |

`GITHUB_TOKEN` is provided by GitHub Actions; pass it as `github_token` so the action can include it in the payload for the CEF agent.

## Inputs

| Input | Required | Default | Description |
|-------|----------|---------|-------------|
| `wallet_uri` | Legacy only | — | CEF wallet URI |
| `notion_api_key` | Legacy only | — | Notion API key |
| `github_token` | No | — | e.g. `${{ secrets.GITHUB_TOKEN }}`. Falls back to `GITHUB_TOKEN` or `CEF_GITHUB_TOKEN` env. |
| `gemini_api_key` | Legacy only | — | Google Gemini API key |
| `agent_service` | Legacy only | — | CEF agent service ID |
| `workspace` | Legacy only | — | CEF workspace ID |
| `stream` | Legacy only | — | CEF event stream ID |
| `wiki_check_branches` | No | `main,master` | Branches that trigger wiki staleness checks |
| `ddc_base_url` | Legacy only | — | DDC compute base URL |
| `sender_mode` | No | `auto` | `auto`, `central`, `vault`, or `legacy` |
| `central_sender_url` | No | — | HTTPS endpoint for the CEF central sender. Set the action default to enable central mode without changing caller workflows. |
| `central_sender_timeout_seconds` | No | `240` | Max wait for the central sender request |

## Environment fallbacks

| Env name | Purpose |
|----------|---------|
| `WALLET_URI` or `CEF_WALLET_URI` | Legacy SDK signer secret, consumed by `Cef-Send-Event-Action` |
| `NOTION_API_KEY` or `CEF_NOTION_API_KEY` | Notion token included in legacy payloads |
| `GEMINI_API_KEY` or `CEF_GEMINI_API_KEY` | Gemini token included in legacy payloads |
| `GITHUB_TOKEN` or `CEF_GITHUB_TOKEN` | GitHub token if not passed as `github_token` |
| `CEF_GITHUB_TRACKER_WIKI_CHECK_BRANCHES` | Default wiki-check branches |
| `CEF_GITHUB_TRACKER_SENDER_MODE` | `auto`, `central`, `vault`, or `legacy` |
| `CEF_GITHUB_TRACKER_CENTRAL_SENDER_URL` | Central sender endpoint |
| `CEF_GITHUB_TRACKER_CENTRAL_SENDER_TIMEOUT_SECONDS` | Central sender timeout |
| `CEF_VAULT_URL` | Vault API URL, consumed by delegated send action |
| `CEF_MARKETPLACE_URL` | Agent Marketplace URL, consumed by delegated send action |
| `CEF_S3_GATEWAY_AUTH_INFO_URL` | S3 Gateway auth/info URL, consumed by delegated send action |
| `CEF_SCOPE` or `CEF_VAULT_SCOPE` | Vault scope |
| `CEF_AGENT_ID` or `CEF_VAULT_AGENT_ID` | Full AgentConnection target id |
| `CEF_AGENT_ALIAS` or `CEF_VAULT_AGENT_ALIAS` | Agent alias when target id is omitted |
| `CEF_CUBBY_ALIAS` or `CEF_VAULT_CUBBY_ALIAS` | Cubby alias when target id is omitted |
| `CEF_VAULT_WALLET_KEYSTORE_B64` | Base64-encoded Vault wallet keystore JSON |
| `CEF_VAULT_WALLET_KEYSTORE_PASSWORD` | Vault wallet keystore password |

## Pinning a version

Use a tag (e.g. `@v1`, `@v1.0.1`) instead of `@main` so updates are intentional:

```yaml
- uses: cef-ai/cef-github-tracker-action@v1
```

## Turning this into a repo

1. Create a new repo (e.g. `cef-ai/cef-github-tracker-action`).
2. Copy the contents of this folder (at least `action.yml` and this README) into the repo root.
3. Commit, push, and create a tag (e.g. `v1`) so others can use `@v1`.
4. In consuming repos, use `uses: cef-ai/cef-github-tracker-action@v1` (replace with your org/repo and tag).
# cef-github-tracker-action
