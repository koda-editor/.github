<p align="center"><img src="https://raw.githubusercontent.com/koda-editor/.github/main/profile/koda-en.jpg" alt="Giant code, light editor" width="100%"></p>

**English** | [Português](https://github.com/koda-editor/.github/blob/main/profile/README.pt-BR.md)

Koda comes as a window (`koda`) and as a terminal app (`koda-tui`), both on the same text engine.

**Website:** [koda-editor.vercel.app](https://koda-editor.vercel.app/?lang=en), with an editor that works on the page itself.

## Repositories

| Repository | What is inside |
| --- | --- |
| [koda-edit](https://github.com/koda-editor/koda-edit) | The editor: text engine, window, terminal, Git, LSP, extensions and optional Agents |
| [koda-site](https://github.com/koda-editor/koda-site) | The project's page, in English and Portuguese, with a demo editor |
| [.github](https://github.com/koda-editor/.github) | This profile and the issue and PR templates shared by the repositories |

## Try it

There is no installer yet. With Git and [Rust](https://rustup.rs):

```bash
git clone https://github.com/koda-editor/koda-edit
cd koda-edit
cargo run --release --locked -p koda-app --bin koda
```

## Get involved

- **Change the editor:** start with [AGENTS.md](https://github.com/koda-editor/koda-edit/blob/main/AGENTS.md) and the [ADRs](https://github.com/koda-editor/koda-edit/tree/main/docs/architecture), both in Portuguese.
- **Change the page:** start with the [koda-site README](https://github.com/koda-editor/koda-site#readme).
- **Report a problem:** open an issue in the repository where it happens.

The code is under the MPL-2.0 license.
