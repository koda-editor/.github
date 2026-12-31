<p align="center"><img src="https://raw.githubusercontent.com/koda-editor/koda-site/main/site/img/koda.svg" alt="Koda" width="96"></p>

<h1 align="center">Koda</h1>

<p align="center">Editor de código nativo e aberto, feito em Rust. Leve, local e sem telemetria.</p>

<p align="center"><img src="https://raw.githubusercontent.com/koda-editor/.github/main/profile/koda.jpg" alt="Código gigante, editor leve" width="100%"></p>

O Koda tem uma versão de janela (`koda`) e uma de terminal (`koda-tui`), sobre o mesmo motor de texto.

## Repositórios

| Repositório | O que tem |
| --- | --- |
| [koda-edit](https://github.com/daniyusk/koda-edit) | O editor: motor de texto, janela, terminal, Git, LSP, extensões e Agentes opcionais |
| [koda-site](https://github.com/koda-editor/koda-site) | A página do projeto, em português e inglês, com um editor de demonstração |
| [.github](https://github.com/koda-editor/.github) | Este perfil e os modelos de issue e PR usados pelos repositórios |

## Experimentar

Ainda não há instalador. Com Git e [Rust](https://rustup.rs):

```bash
git clone https://github.com/daniyusk/koda-edit
cd koda-edit
cargo run --release --locked -p koda-app --bin koda
```

## Participar

- **Mudar o editor:** comece pelo [AGENTS.md](https://github.com/daniyusk/koda-edit/blob/main/AGENTS.md) e pelos [ADRs](https://github.com/daniyusk/koda-edit/tree/main/docs/architecture).
- **Mudar a página:** comece pelo [README do koda-site](https://github.com/koda-editor/koda-site#readme).
- **Relatar um problema:** abra uma issue no repositório onde ele acontece.

Código sob a licença MPL-2.0.
