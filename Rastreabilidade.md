# Rastreabilidade e cobertura documental

Aplicativo **0.1.0**, framework **2.0.0**. Código `cd5115712481a2727492098ac425309f37e788e1`. Inventário de **87 fontes** e **12 funcionalidades/módulos**, todos relacionados abaixo. Hashes de fontes são prefixados SHA-256 no manifesto. A revisão independente e a CI do PR confirmam conteúdo e execução; contar páginas não é prova de entrega.

| Funcionalidade | Requisito/regra | Página oficial | Cenário existente | Commit |
| --- | --- | --- | --- | --- |
| SNAKE-01 — Partida e pontuação | RN-0004 | [Fluxo completo](Funcionalidade-01) | `src/web/game.test.ts:newGame` | `cd5115712481a2727492098ac425309f37e788e1` |
| SNAKE-02 — Telas, teclado e pausa | RN-0002, RN-0004, RN-0005 | [Fluxo completo](Funcionalidade-02) | `src/web/ui.test.ts:keyboard navigation` | `cd5115712481a2727492098ac425309f37e788e1` |
| SNAKE-03 — Renderização e identidade | RN-0004 | [Fluxo completo](Funcionalidade-03) | `tests/aceite/28-partida-completa/browser.test.ts:CA-8` | `cd5115712481a2727492098ac425309f37e788e1` |
| SNAKE-04 — Ranking público e desempate | RN-0001 | [Fluxo completo](Funcionalidade-04) | `src/interface/http/ranking.test.ts:test(` | `cd5115712481a2727492098ac425309f37e788e1` |
| SNAKE-05 — Envio e validação de placar | RN-0005 | [Fluxo completo](Funcionalidade-05) | `src/interface/http/submit-score.test.ts:test(` | `cd5115712481a2727492098ac425309f37e788e1` |
| SNAKE-06 — Limite de envios e IP confiável | RN-0006 | [Fluxo completo](Funcionalidade-06) | `src/interface/http/seguranca/score-limit.test.ts:ScoreLimit` | `cd5115712481a2727492098ac425309f37e788e1` |
| SNAKE-07 — HTTP, saúde e proteção de respostas | RN-0002, RN-0003 | [Fluxo completo](Funcionalidade-07) | `src/interface/http/security-headers.test.ts:test(` | `cd5115712481a2727492098ac425309f37e788e1` |
| SNAKE-08 — Persistência e migrações SQLite | RN-0001, RN-0003, RN-0005 | [Fluxo completo](Funcionalidade-08) | `tests/migracoes/migracoes.test.ts:test(` | `cd5115712481a2727492098ac425309f37e788e1` |
| SNAKE-09 — Inicialização e configuração | RN-0002, RN-0003 | [Fluxo completo](Funcionalidade-09) | `src/interface/startup.test.ts:startup migrates` | `cd5115712481a2727492098ac425309f37e788e1` |
| SNAKE-10 — Seleção de testes e ferramentas | RF-QUALIDADE | [Fluxo completo](Funcionalidade-10) | `tests/scripts/affected-tests.native.mjs:unknown, deleted, empty and unsafe` | `cd5115712481a2727492098ac425309f37e788e1` |
| SNAKE-11 — Build, contratos e distribuição | RF-ENTREGA | [Fluxo completo](Funcionalidade-11) | `tests/empacotamento/smoke.test.ts:test(` | `cd5115712481a2727492098ac425309f37e788e1` |
| SNAKE-12 — Esteira, manutenção e documentação pública | RF-ENTREGA | [Fluxo completo](Funcionalidade-12) | `.bigbang/tests/test_workflows.py:PipelinesSeguros` | `cd5115712481a2727492098ac425309f37e788e1` |

## Inventário e exclusões

As raízes incluem toda implementação do sistema, recursos, scripts, contratos, build, configuração e Actions geradas. Novas fontes nessas raízes sem rastreio bloqueiam entrega. Testes são evidências separadas; Markdown histórico não é módulo. A camada .bigbang é uma dependência oficial versionada, com sua [matriz própria](https://github.com/BrunodosSantosVaz/big-bang/wiki/Rastreabilidade) e [release 2.0.0](https://github.com/BrunodosSantosVaz/big-bang/releases/tag/v2.0.0). Sua integração local, configuração e Actions são inventariadas aqui.

## Como conferir

`bb documentacao inventario` lista fontes e hashes. `bb documentacao validar --publicada --comunidade` exige conteúdo, rastreabilidade, links, HEAD oficial e comunidade. Atualizar só o hash sem rever comportamento não é permitido. Os testes citados existem; resultado atual é responsabilidade da CI do SHA entregue.

A proposta da Wiki tem Git próprio, base fixada, branch de revisão e publicação por fast-forward. Mudança concorrente bloqueia publicação, sem força ou perda de conteúdo. Originais só são retirados após confirmar HEAD oficial. Identificação de commits do código e da Wiki consta no manifesto e no PR.
