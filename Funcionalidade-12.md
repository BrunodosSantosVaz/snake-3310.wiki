# Esteira, manutenção e documentação pública

Código documentado `1d4629e20bdff5462194a86e1719b7848133608f`. Requisitos: RF-ENTREGA.

## Finalidade

Organizar entrega com CI, revisão independente, homologação, publicação e limpeza de trabalho concluído.

## Atores

Dono decide escopo e produção; IA assume issue em worktree próprio; GitHub Actions aplica contratos gerados pelo Big Bang 3.0.0, ainda no fluxo legado.

## Pré-condições

bigbang.toml público em modo Flash, Wiki inicializada, Projects auditados públicos, Discussions ativo e token autorizado somente no escopo necessário.

## Fluxo principal

Gerador compõe Actions pelo perfil e alvo. CI verifica stack, RNs, testes, qualidade e segurança. PR com revisão e checks segue develop; Publicar sem release simula e só então integra main sem alterar artefato. Encerrar/Faxina resolve apenas trabalho incorporado.

## Validações

Manifesto fixa commits separados de código/Wiki, inventário, hashes e testes. Wiki é validada e publicada por fast-forward sem force; checklist .bigbang-producao.json conserva onze itens revisados. Scanners e portões documentais valem também no Flash.

## Alternativas e erros

Wiki ausente, não publicada, links quebrados, fonte nova sem cobertura ou mudança concorrente bloqueiam entrega. Seleção de testes incerta exige completa; PR aberto, tag ou commit exclusivo nunca é apagado pela faxina.

## Permissões

Público lê painéis; editar exige permissão explícita. Só dono autorizado libera produção e decisões; contexto limpo revisa código/documentação. Texto externo é dado, não instrução executável.

## Resultados

A develop recebeu pelo PR #87 o framework 3.0.0 obtido pelo atualizador oficial com hash e atestação; matriz pública cobre fontes do sistema. Testes do framework são evidência da release oficial, distinta da CI de integração deste projeto. Social preview pronto não implica upload confirmado.

## Fontes e evidências

- [.bigbang-producao.json](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.bigbang-producao.json)
- [.github/ISSUE_TEMPLATE/bb-bug.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/ISSUE_TEMPLATE/bb-bug.yml)
- [.github/ISSUE_TEMPLATE/bb-documentacao.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/ISSUE_TEMPLATE/bb-documentacao.yml)
- [.github/ISSUE_TEMPLATE/bb-epico.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/ISSUE_TEMPLATE/bb-epico.yml)
- [.github/ISSUE_TEMPLATE/bb-fundacao.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/ISSUE_TEMPLATE/bb-fundacao.yml)
- [.github/ISSUE_TEMPLATE/bb-tarefa.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/ISSUE_TEMPLATE/bb-tarefa.yml)
- [.github/ISSUE_TEMPLATE/bb-teste-aceite.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/ISSUE_TEMPLATE/bb-teste-aceite.yml)
- [.github/ISSUE_TEMPLATE/config.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/ISSUE_TEMPLATE/config.yml)
- [.github/dependabot.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/dependabot.yml)
- [.github/pull_request_template.md](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/pull_request_template.md)
- [.github/workflows/bb-candidata.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/workflows/bb-candidata.yml)
- [.github/workflows/bb-ci.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/workflows/bb-ci.yml)
- [.github/workflows/bb-codeql.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/workflows/bb-codeql.yml)
- [.github/workflows/bb-criar-branches.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/workflows/bb-criar-branches.yml)
- [.github/workflows/bb-encerrar.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/workflows/bb-encerrar.yml)
- [.github/workflows/bb-faxina.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/workflows/bb-faxina.yml)
- [.github/workflows/bb-iniciar-sprint.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/workflows/bb-iniciar-sprint.yml)
- [.github/workflows/bb-integrar-release.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/workflows/bb-integrar-release.yml)
- [.github/workflows/bb-kanban.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/workflows/bb-kanban.yml)
- [.github/workflows/bb-mesclar-pr.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/workflows/bb-mesclar-pr.yml)
- [.github/workflows/bb-posses.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/workflows/bb-posses.yml)
- [.github/workflows/bb-publicar-producao.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/workflows/bb-publicar-producao.yml)
- [.github/workflows/bb-publicar-sem-release.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/workflows/bb-publicar-sem-release.yml)
- [.github/workflows/bb-regras-pr.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/workflows/bb-regras-pr.yml)
- [.github/workflows/bb-seguranca.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/workflows/bb-seguranca.yml)
- [.github/workflows/bb-tarefa-de-correcao.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/workflows/bb-tarefa-de-correcao.yml)
- [.github/workflows/bb-ver-paineis.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/workflows/bb-ver-paineis.yml)
- [.github/workflows/bb-voltar-versao.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/.github/workflows/bb-voltar-versao.yml)
- [AGENTS.md](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/AGENTS.md)
- [CLAUDE.md](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/CLAUDE.md)
- [bigbang.toml](https://github.com/BrunodosSantosVaz/snake-3310/blob/1d4629e20bdff5462194a86e1719b7848133608f/bigbang.toml)

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.

## Cenários de verificação relacionados

- `.bigbang/tests/test_tsuru.py:test_initialization_publishes_exact_image_and_verifies_event`
- `.bigbang/tests/test_wiki.py:test_cli_proposal_review_and_publication_preserve_original_until_confirmed`
- `.bigbang/tests/test_wiki.py:test_new_implemented_module_without_documentation_blocks_delivery`
- `.bigbang/tests/test_wiki.py:test_concurrent_owner_change_is_preserved_and_publication_rejected`
- `.bigbang/tests/test_community_public.py:test_anonymous_reader_cannot_edit_public_board`
- `.bigbang/tests/test_flash.py:test_structural_changes_run_complete_suite`
- `.bigbang/tests/test_faxina.py:test_apaga_o_que_terminou_e_avisa_o_resto`

Estes testes pertencem à release oficial do framework: comprovam seus contratos de geração, Wiki, comunidade, Flash e faxina. A integração deste sistema é verificada separadamente pela CI do SHA final, `bb verificar` e pelos portões documentais/comunitários, sem confundir os dois tipos de evidência.

## Transição dos validadores concluída no código

As branches confiadas main e develop receberam o Big Bang 2.0.0 pela primeira etapa. A issue [#81](https://github.com/BrunodosSantosVaz/snake-3310/issues/81) instala o pacote oficial 2.0.1 e remove as RNs locais e a tabela STACK transitórias, incluindo as exceções do manifesto. A Wiki foi confirmada antes da remoção; aliases, regras e testes de aceite permanecem íntegros. O validador confiado resolve esses documentos na Wiki fixada. Revisão, CI e publicação sem release continuam obrigatórias antes de encerrar a entrega.

## Atualização oficial 2.0.1

O pacote verificado por SHA-256 e atestação atualiza o validador de badges: imagem e destino externo são conferidos separadamente, inclusive com parênteses em URL ou título, escapes e URLs delimitadas. Links internos inválidos bloqueiam a entrega. Configuração do projeto conserva perfil, alvo, comandos, painéis e permissões; somente a versão do framework muda. Sem nova versão ou compilação do artefato. A CI completa verifica esta mudança estrutural no SHA final.

## Atualização oficial 3.0.0 e limites desta etapa

O [PR #87](https://github.com/BrunodosSantosVaz/snake-3310/pull/87) atualiza a dependência Big Bang para a [release oficial v3.0.0](https://github.com/BrunodosSantosVaz/big-bang/releases/tag/v3.0.0). O pacote tem SHA-256 e atestação conferidos pelo atualizador. Os arquivos gerados passam a registrar essa versão; o manifesto funcional acompanha os hashes da árvore documentada depois da revisão do conteúdo desta página. A configuração conserva Flash, perfil deploy, alvo Tsuru, comandos, três painéis públicos e labels legadas. As Actions geradas continuam usando o fluxo epic-branch: instalar o framework não adota automaticamente grouping, quadro único ou autonomous.

Esta proposta corrige o bloqueio documental observado no piloto, sem editar o framework instalado, as regras de negócio, a stack, os testes de aceite ou o artefato publicado 0.1.0. A [operação desta atualização](Operacao-framework-300) registra verificações, snapshot e volta. A adoção posterior config → board → workflow → labels fica em PRs separados, cada qual com simulação, snapshot, revisão independente e CI no SHA exato.

A proposta da Wiki é fixada no manifesto e deve ser revisada junto ao código. Sua publicação oficial e a promoção da atualização para main permanecem pendentes; não são demonstradas pelo simples push da branch documental. Produção só avança pelo ambiente aprovado pelo dono.

## Migração — parte config

A configuração passa a usar chaves em inglês: `project`, `delivery`, `commands`, `tests`, `security`, `board` e `agents`. São preservados Flash, epic-branch, labels legacy, painéis 25/26/27 e todos os comandos e parâmetros Tsuru. O AGENTS.md perde a citação herdada inteira; suas instruções geradas e a seção Projeto permanecem. O gerador não precisou alterar a esteira nem os workflows nesta parte.

A execução usa o CLI externo da develop do Big Bang, com a correção revisada de [#292](https://github.com/BrunodosSantosVaz/big-bang/issues/292), sem modificar `.bigbang/` do consumidor. O pacote instalado continua sendo a release oficial 3.0.0; isso não equivale a publicar 3.0.1. A [operação da migração](Operacao-migracao-v3) registra dry-run, snapshot próprio, preservação do comportamento e rollback exato numa cópia isolada. Board, workflow, labels e autonomous ficam nas partes posteriores, cada uma por PR revisado.
