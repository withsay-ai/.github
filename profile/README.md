<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/withsay-ai/.github/main/profile/assets/withsay-org-banner-dark.svg">
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/withsay-ai/.github/main/profile/assets/withsay-org-banner-light.svg">
  <img alt="withsay.ai: the w/ symbol draws itself and a strike is drawn through &quot;say&quot;. Trust the world, not the transcript." src="https://raw.githubusercontent.com/withsay-ai/.github/main/profile/assets/withsay-org-banner-light.svg" width="100%">
</picture>

### Your agent said "done." Withsay.ai checks.

Withsay.ai compares what an AI agent says it did with evidence the agent did not write: its own tool calls, git, the file system, a re-run of the tests. Each verdict is kept as a signed receipt in an append-only log. A claim that does not hold is struck where it stands, left readable, with an erratum attached. Verdicts come from probes and fixed rules, never from a model.

| Repository | What it holds |
| --- | --- |
| [**withsay**](https://github.com/withsay-ai/withsay) | The framework. Rust workspace, the `withsay` CLI, Python and TypeScript clients, adapters and plugins. Start here. |
| [withsay-docs](https://github.com/withsay-ai/withsay-docs) | The book, design documents, operations notes and the source of withsay.ai |
| [withsay-examples](https://github.com/withsay-ai/withsay-examples) | Runnable examples and stories |
| [withsay-bench](https://github.com/withsay-ai/withsay-bench) | Extraction evaluation data and scripts, live-store checks |
| [.github](https://github.com/withsay-ai/.github) | Issue forms, pull request template and community guidance |

```sh
git clone --recurse-submodules https://github.com/withsay-ai/withsay.git
cd withsay
cargo install --path crates/withsay-cli
```

Builds from source with Rust 1.95 or newer. Packaged binaries are not published yet.

[withsay.ai](https://withsay.ai/) · [Docs](https://withsay.ai/docs/) · [Contributing](https://github.com/withsay-ai/withsay/blob/main/CONTRIBUTING.md) · [Security](https://github.com/withsay-ai/.github/blob/main/SECURITY.md)
