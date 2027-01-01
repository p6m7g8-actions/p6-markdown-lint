# p6m7g8-actions/p6-markdown-lint

- [p6m7g8-actions/p6-markdown-lint](#p6m7g8-actionsp6-markdown-lint)
  - [Inputs](#inputs)
  - [Usage](#usage)

Composite action that runs markdownlint on the Markdown files of the calling repository.
A repo-committed `.markdownlint.*` config wins, otherwise a 120 column default is used.

## Inputs

| Input | Description | Required | Default |
| ----- | ----------- | -------- | ------- |
| `markdownlint` | Runs markdownlint | no | `true` |

## Usage

```yml
      - name: Lint Markdown
        uses: p6m7g8-actions/p6-markdown-lint@main
```
