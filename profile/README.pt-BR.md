<p align="center"><img src="https://raw.githubusercontent.com/koda-editor/.github/main/profile/koda.jpg" alt="Código gigante, editor leve" width="100%"></p>

[English](README.md) | **Português**

O Koda tem uma versão de janela (`koda`) e uma de terminal (`koda-tui`), sobre o mesmo motor de texto.

**Site:** [koda-editor.vercel.app](https://koda-editor.vercel.app), com um editor que funciona na própria página.

## Repositórios

| Repositório | O que tem |
| --- | --- |
| [koda-edit](https://github.com/koda-editor/koda-edit) | O editor: motor de texto, janela, terminal, Git, LSP, extensões e Agentes opcionais |
| [koda-site](https://github.com/koda-editor/koda-site) | A página do projeto, em português e inglês, com um editor de demonstração |
| [.github](https://github.com/koda-editor/.github) | Este perfil e os modelos de issue e PR usados pelos repositórios |

## Experimentar

Ainda não há instalador. Com Git e [Rust](https://rustup.rs):

```bash
git clone https://github.com/koda-editor/koda-edit
cd koda-edit
cargo run --release --locked -p koda-app --bin koda
```

## Participar

- **Mudar o editor:** comece pelo [AGENTS.md](https://github.com/koda-editor/koda-edit/blob/main/AGENTS.md) e pelos [ADRs](https://github.com/koda-editor/koda-edit/tree/main/docs/architecture).
- **Mudar a página:** comece pelo [README do koda-site](https://github.com/koda-editor/koda-site/blob/main/README.pt-BR.md).
- **Relatar um problema:** abra uma issue no repositório onde ele acontece.

Código sob a licença MPL-2.0.
