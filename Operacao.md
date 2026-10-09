# Operação, testes e recuperação

Produção: https://tsuru.frontzap.com.br/snake-3310/ · Homologação: https://tsuru.frontzap.com.br/snake-3310-hom/. Uma imagem Node/UI/API, uma réplica por ambiente e PVCs separados. SQLITE_PATH=/data/snake.sqlite e BASE_PATH específico. Ready confirma banco; health confirma processo.

- [README](Historico-docs-operacao-README)
- [backup-restauracao](Historico-docs-operacao-backup-restauracao)
- [bootstrap-sem-release-55](Historico-docs-operacao-bootstrap-sem-release-55)
- [ci](Historico-docs-operacao-ci)
- [deploy](Historico-docs-operacao-deploy)
- [documentacao-20](Historico-docs-operacao-documentacao-20)
- [documentacao-34](Historico-docs-operacao-documentacao-34)
- [documentacao-68](Historico-docs-operacao-documentacao-68)
- [empacotamento](Historico-docs-operacao-empacotamento)
- [evidencias-empacotamento-19](Historico-docs-operacao-evidencias-empacotamento-19)
- [framework-155](Historico-docs-operacao-framework-155)
- [incidente](Historico-docs-operacao-incidente)
- [producao-010](Historico-docs-operacao-producao-010)
- [rotacao-segredos](Historico-docs-operacao-rotacao-segredos)
- [voltar-versao](Historico-docs-operacao-voltar-versao)

## Manutenção atual do framework

Big Bang **2.0.0** instalado pelo atualizador oficial com verificação SHA-256 e atestação. PR [#80](https://github.com/BrunodosSantosVaz/snake-3310/pull/80) e issue [#79](https://github.com/BrunodosSantosVaz/snake-3310/issues/79) registram esta entrega. Modo **Flash** foi autorizado; testes permanecem escritos antes, rodados ao final, com suíte completa na mudança estrutural da esteira e antes de produção.

Publicar sem release conserva versão e bytes do artefato. Executa-se simulação antes da publicação real autorizada, revisão independente e CI do SHA entregue. A Wiki precisa estar publicada e validada; nenhum scanner ou teste é desligado. Na finalização, apenas branches incorporadas e sem trabalho exclusivo são removidas.

Os recibos finais de CI/publicação são registrados na issue; referências históricas a v1.5.5 documentam a manutenção anterior e não o framework instalado agora. Não se presume novo ensaio físico, novo backup externo ou novo deploy do binário por atualizar documentação.

## Ponte de compatibilidade do validador confiado

A branch de destino ainda executa o Big Bang 1.5.5 para julgar o PR de atualização. Esse código confiado lê RNs locais e a tabela de dependências de STACK.md; ele ainda não sabe resolver a Wiki. O commit [`a51de92b0c5d9dab77e97942d3129ae19f78f3cb`](https://github.com/BrunodosSantosVaz/snake-3310/commit/a51de92b0c5d9dab77e97942d3129ae19f78f3cb) preserva somente esses contratos de entrada, explicitamente classificados no manifesto. A documentação oficial continua na Wiki. Nenhum portão é desligado ou substituído.

Depois da atualização oficial na main/develop, uma tarefa própria remove os contratos transitórios, pois o validador 2.0.0 lê os aliases da Wiki publicada. Essa remoção passa por PR, CI e revisão independente. RNs/aceites e artefato continuam inalterados. A migração só termina depois dessa segunda etapa; a presença temporária é declarada, não conclusão documental definitiva.
