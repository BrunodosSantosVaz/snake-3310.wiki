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

## Manutenção anterior do framework 2.0.1

Big Bang **2.0.1** instalado pelo atualizador oficial com verificação SHA-256 e atestação. PR [#84](https://github.com/BrunodosSantosVaz/snake-3310/pull/84) e issue [#81](https://github.com/BrunodosSantosVaz/snake-3310/issues/81) registram esta entrega. Modo **Flash** foi autorizado; testes permanecem escritos antes, rodados ao final, com suíte completa na mudança estrutural da esteira e antes de produção.

Publicar sem release conserva versão e bytes do artefato. Executa-se simulação antes da publicação real autorizada, revisão independente e CI do SHA entregue. A Wiki precisa estar publicada e validada; nenhum scanner ou teste é desligado. Na finalização, apenas branches incorporadas e sem trabalho exclusivo são removidas.

Os recibos finais de CI/publicação são registrados na issue; referências históricas a v1.5.5 documentam a manutenção anterior e não o framework instalado agora. Não se presume novo ensaio físico, novo backup externo ou novo deploy do binário por atualizar documentação.

## Transição dos validadores concluída no código

As branches confiadas main e develop receberam o Big Bang 2.0.0 pela primeira etapa. A issue [#81](https://github.com/BrunodosSantosVaz/snake-3310/issues/81) instala o pacote oficial 2.0.1 e remove as RNs locais e a tabela STACK transitórias, incluindo as exceções do manifesto. A Wiki foi confirmada antes da remoção; aliases, regras e testes de aceite permanecem íntegros. O validador confiado resolve esses documentos na Wiki fixada. Revisão, CI e publicação sem release continuam obrigatórias antes de encerrar a entrega.

## Atualização atual do framework para 3.0.0

A [proposta do PR #87](https://github.com/BrunodosSantosVaz/snake-3310/pull/87) contém Big Bang 3.0.0 e mantém Flash, Tsuru e o fluxo legado. O [registro operacional](Operacao-framework-300) apresenta verificações, o bloqueio documental resolvido na proposta e o snapshot com volta ensaiada. Nenhuma nova imagem, release do jogo ou mudança de produção faz parte deste PR. Migração v3, controles e piloto autonomous serão executados depois, em partes revisadas separadamente.

## Piloto da v3 — configuração

A [migração guiada](Operacao-migracao-v3) usa configuração em inglês e mantém três painéis e epic-branch nesta parte. A normalização não publica artefato nem muda controles do GitHub. Cada etapa exige simulação, snapshot separado, volta testada e PR revisado antes da seguinte.
