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

Decisões técnicas e justificativas estão em [Histórico](Historico); diagramas históricos preservam o contexto de cada decisão, com SQLite como armazenamento vigente.

## Visão arc42 enxuta

### Objetivos e restrições

Partida retrô pública com ranking leve, prefixos hom/produção separados e nenhum cadastro. Node 24.18.1 e SQLite nativo, uma réplica, ARM64 e PVC durável são restrições da entrega atual.

### Contexto e blocos

Jogador usa navegador; front faz HTTP com Fastify; aplicação valida e repositório grava SQLite. Tsuru/NPM são fronteiras operacionais, GitHub organiza entrega. Domínio/aplicação são independentes da interface, infraestrutura implementa portas.

### Fluxos relevantes em execução

Inicialização abre arquivo persistente, aplica migrações e escuta somente após sucesso. Tick puro altera partida; POST valida/limita/grava; GET ordena dez placares e UI mostra cinco. Ready consulta o banco; health apenas processo.

### Distribuição e operação

UI e API compartilham imagem não root UID1000; hom/produção têm prefixos e PVCs distintos. Migração roda no mesmo arquivo antes da porta. Backup SQLite consistente cifrado usa cron e retenção14dias, com restauração local documentada.

### Conceitos transversais e qualidade

Validação nas fronteiras, contratos tipados, identidade aprovada, sem segredo no código e testes por camada. Flash concentra execuções e não desliga scanners, revisão ou documentação. Wiki fixa SHA próprio e SHA de código; publicação sem force protege concorrência. Cobertura80% domínio/aplicação, lint/tipos/arquitetura e CI do SHA continuam ativos.

### Decisões e riscos

ADRs registram substituição de PostgreSQL/PGlite por SQLite e escolha Flash/Tsuru. Pontuação plausível não comprova partida; filtro de apelido pode rejeitar nomes legítimos; limite em memória não coordena múltiplas réplicas; backup e chave no mesmo host não protegem perda total. Não há escala horizontal nem custódia externa comprovadas.

Detalhes de cada fluxo e cenários reais estão em [Funcionalidades](Funcionalidades); diagramas C4 e histórico permanecem acessíveis acima.
