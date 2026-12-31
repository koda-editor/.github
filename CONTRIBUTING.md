# Contribuir com o Koda

1. Escolha o repositório certo: [koda-edit](https://github.com/koda-editor/koda-edit) para o editor, [koda-site](https://github.com/koda-editor/koda-site) para a página.
2. Leia o `AGENTS.md` dele. As regras valem para pessoas e agentes de IA.
3. Crie uma branch a partir da `main`: `feat/…`, `fix/…`, `docs/…`, `test/…` ou `chore/…`.
4. Escreva os commits no formato `tipo(área): descrição`, em inglês. Exemplo: `fix(run): find JavaScript test files on Windows`.
5. Rode as verificações do repositório.
6. Abra um PR com um assunto só e conte também o que você não testou.

Decisão de arquitetura vira um ADR em `docs/architecture`.

## Verificações do editor

```bash
cargo fmt --all --check
cargo clippy --workspace --all-targets -- -D warnings
cargo test --workspace
```

As contribuições são distribuídas sob a MPL-2.0.
