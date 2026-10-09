# Esteira, manutenção e documentação pública

Código documentado `cd5115712481a2727492098ac425309f37e788e1`. Requisitos: RF-ENTREGA.

## Finalidade

Organizar entrega com CI, revisão independente, homologação, publicação e limpeza de trabalho concluído.

## Atores

Dono decide escopo e produção; IA assume issue em worktree próprio; GitHub Actions aplica contratos gerados pelo Big Bang 2.0.0.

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

Framework 2.0.0 instalado pelo atualizador oficial com hash e atestação; matriz pública cobre fontes do sistema. Testes do framework são evidência da release oficial, distinta da CI de integração deste projeto. Social preview pronto não implica upload confirmado.

## Fontes e evidências

- [.bigbang-producao.json](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.bigbang-producao.json)
- [.github/ISSUE_TEMPLATE/bb-bug.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/ISSUE_TEMPLATE/bb-bug.yml)
- [.github/ISSUE_TEMPLATE/bb-documentacao.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/ISSUE_TEMPLATE/bb-documentacao.yml)
- [.github/ISSUE_TEMPLATE/bb-epico.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/ISSUE_TEMPLATE/bb-epico.yml)
- [.github/ISSUE_TEMPLATE/bb-fundacao.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/ISSUE_TEMPLATE/bb-fundacao.yml)
- [.github/ISSUE_TEMPLATE/bb-tarefa.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/ISSUE_TEMPLATE/bb-tarefa.yml)
- [.github/ISSUE_TEMPLATE/bb-teste-aceite.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/ISSUE_TEMPLATE/bb-teste-aceite.yml)
- [.github/ISSUE_TEMPLATE/config.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/ISSUE_TEMPLATE/config.yml)
- [.github/dependabot.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/dependabot.yml)
- [.github/pull_request_template.md](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/pull_request_template.md)
- [.github/workflows/bb-candidata.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/workflows/bb-candidata.yml)
- [.github/workflows/bb-ci.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/workflows/bb-ci.yml)
- [.github/workflows/bb-codeql.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/workflows/bb-codeql.yml)
- [.github/workflows/bb-criar-branches.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/workflows/bb-criar-branches.yml)
- [.github/workflows/bb-encerrar.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/workflows/bb-encerrar.yml)
- [.github/workflows/bb-faxina.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/workflows/bb-faxina.yml)
- [.github/workflows/bb-iniciar-sprint.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/workflows/bb-iniciar-sprint.yml)
- [.github/workflows/bb-integrar-release.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/workflows/bb-integrar-release.yml)
- [.github/workflows/bb-kanban.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/workflows/bb-kanban.yml)
- [.github/workflows/bb-mesclar-pr.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/workflows/bb-mesclar-pr.yml)
- [.github/workflows/bb-posses.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/workflows/bb-posses.yml)
- [.github/workflows/bb-publicar-producao.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/workflows/bb-publicar-producao.yml)
- [.github/workflows/bb-publicar-sem-release.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/workflows/bb-publicar-sem-release.yml)
- [.github/workflows/bb-regras-pr.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/workflows/bb-regras-pr.yml)
- [.github/workflows/bb-seguranca.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/workflows/bb-seguranca.yml)
- [.github/workflows/bb-tarefa-de-correcao.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/workflows/bb-tarefa-de-correcao.yml)
- [.github/workflows/bb-ver-paineis.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/workflows/bb-ver-paineis.yml)
- [.github/workflows/bb-voltar-versao.yml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.github/workflows/bb-voltar-versao.yml)
- [AGENTS.md](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/AGENTS.md)
- [CLAUDE.md](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/CLAUDE.md)
- [bigbang.toml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/bigbang.toml)
- Cenário existente `.bigbang/tests/test_workflows.py:PipelinesSeguros`.

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.
