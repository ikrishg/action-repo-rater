<div align="center">
  <img src="https://github.com/EddieHubCommunity.png" height="100px" width="100px" style="border-radius: 100%;" alt="EddieHub logo" />
  <h1>Repo Rater Action</h1>
  <p>A GitHub Action that commented on closed issues and pull requests asking for a vote on EddieHub RepoRater.</p>
</div>

> **Status: archived, only a comment bot now.** [RepoRater](https://github.com/EddieHubCommunity/RepoRater) was shut down and its upstream repository is archived. The site this action linked to (`repo-rater.eddiehub.io`) did not resolve when last checked (December 2026). If you still use the action, it posts a comment with a dead link. Do not add it to new repositories.

## What it was

When an issue or pull request was closed, the action posted a comment asking contributors to rate the repository's developer experience on RepoRater and to star it. It is a small composite action built on `actions/github-script`. It does not call the RepoRater API and does not use [repo-rater.js](https://github.com/ikrishg/repo-rater.js). It only linked to the website.

## What it depended on that is gone

- The RepoRater website and its `/rate` page, which the default message links to. You can set your own `message` input, but then there is nothing left that the action is for.

## Usage (for reference)

Allow GitHub Actions to write comments (Settings, Actions, General, Workflow permissions: read and write). Then add `.github/workflows/repo-rater.yml`:

```yml
name: repo-rater
run-name: repo-rater (#${{ github.event.issue.number || github.event.pull_request.number }})

permissions:
  issues: write
  pull-requests: write

on:
  issues:
    types: [closed]
  pull_request:
    types: [closed]

jobs:
  repo-rater:
    runs-on: ubuntu-latest
    steps:
      - uses: ikrishg/action-repo-rater@v1.0.6
        with:
          github-token: ${{ secrets.GITHUB_TOKEN }}
```

There is no floating `v1` tag. Two things to know about the releases:

- `v1.0.6`, the last one, pastes `message` straight into its script. Keep the default message, or write one line without quotes or backslashes, and never build it from issue or pull request text: that would let the author run code in your workflow. The fix is on `main` only.
- Do not use `v1.0.5`. Its token default reads `secrets`, which an action file cannot do, so it fails to load.

## Inputs

| Key | Description | Required | Default |
| --- | --- | --- | --- |
| `github-token` | Token used to post the comment. Use a personal token if you want the comment to come from a user instead of `github-actions`. | yes | `${{ github.token }}` |
| `message` | Comment text (Markdown). | yes | A thank-you note linking to the RepoRater rating page for the current repository. |

## License

GPL-3.0. See [LICENSE](LICENSE).
