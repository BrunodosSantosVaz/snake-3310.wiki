# Histórico, versões e decisões

- [Changelog](Changelog)
- [Memória histórica](Historico-docs-memoria)
- [ADR-0001-stack](ADR-0001-stack)
- [ADR-0002-testes-com-pglite](ADR-0002-testes-com-pglite)
- [ADR-0003-sqlite-embutido](ADR-0003-sqlite-embutido)
- [ADR-0004-flash-tsuru-ci](ADR-0004-flash-tsuru-ci)
- [2026-10-06-sqlite](Historico-docs-pesquisa-2026-10-06-sqlite)
- [2026-10-06-stack](Historico-docs-pesquisa-2026-10-06-stack)
- [2026-10-07-ci-node-vitest](Historico-docs-pesquisa-2026-10-07-ci-node-vitest)
- [65-producao-010](Historico-docs-validacao-65-producao-010)

Esta migração preserva o conhecimento dos documentos originais e o histórico Git da Wiki. Aplicativo 0.1.0 permanece produção; atualização do framework e fonte documental ocorre em ciclo sem release do aplicativo. Fontes e decisões atuais são identificadas pelo commit `d36b9cea1ffb0b1b75c68d24dcbb864156946c72`.

- [ADR-0005-wiki-publica](ADR-0005-wiki-publica)

- [Atualização oficial Big Bang 3.0.0 e piloto](Operacao-framework-300): proposta no PR #87; aplicativo 0.1.0 e decisões anteriores preservados.

## Piloto v3 — parte config

[Configuração em inglês](Operacao-migracao-v3), com comportamento legado preservado, remoção completa da citação herdada e snapshot/rollback. O CLI externo da develop contém a correção #292; o consumidor preserva o framework instalado 3.0.0. Sem nova release ou publicação de produção nesta parte.
