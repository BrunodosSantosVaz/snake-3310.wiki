# Arquitetura e integrações

O navegador contém motor de partida e UI. Fastify aplica limites e validações, invoca casos de uso e usa SQLite nativo em PVC. Interface depende de aplicação/domínio; infraestrutura implementa portas. Front fala somente HTTP, jamais SQL.

```mermaid
flowchart LR
 Jogador --> Navegador
 Navegador -->|HTTPS JSON| Fastify
 Fastify --> Aplicacao
 Aplicacao --> Repositorio
 Repositorio -->|node:sqlite| PVC
```

- [README](Historico-docs-arquitetura-README)
- [conteineres](Historico-docs-arquitetura-conteineres)
- [contexto](Historico-docs-arquitetura-contexto)
- [inventario](Historico-docs-dados-inventario)

Decisões técnicas e justificativas estão em [Histórico](Historico); diagramas históricos preservam o contexto de cada decisão, com SQLite ou imagem offline como estado atual.
