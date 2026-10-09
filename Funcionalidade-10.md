# Seleção de testes e ferramentas

Código documentado `cd5115712481a2727492098ac425309f37e788e1`. Requisitos: RF-QUALIDADE.

## Finalidade

Executar testes relevantes no Flash sem reduzir os portões de qualidade, cobertura e segurança.

## Atores

Desenvolvedor escreve testes antes; bb testes decide plano; scripts consultam grafo Vitest/Vite, seleções de aceite e comandos nativos.

## Pré-condições

Instalação usa Node 24.18.1 e npm ci; CI confere SHA-256 do download antes de extrair, em x64 ou ARM64.

## Fluxo principal

Manifesto BB_ARQUIVOS_ALTERADOS aponta para arquivo JSON de caminhos. Grafo identifica unidades relacionadas; mapeamento inclui aceites por servidor e front; cobertura avalia módulos afetados e dependências. Aceite de navegador prepara build e Chromium.

## Validações

Quatro limites de cobertura permanecem em 80% no domínio/aplicação. Contratos de design, arquitetura e acessibilidade são verificados por scripts e testes reais.

## Alternativas e erros

Seleção vazia, desconhecida, deletada, insegura ou grafo falho exige suíte completa. Estrutura, produção e versões major/minor também exigem completa. Falha de ferramenta não vira sucesso.

## Permissões

Scripts são código revisado; prosa da Wiki não concede execução. Smoke recebe URL de ambiente e não deve gravar dados de produção para capturas.

## Resultados

Uma rodada ao final do lote evita repetição por hábito; novas mudanças ou falhas justificam outra. Scripts de ensaio escrevem capturas em docs/imagens durante a execução. As capturas demonstrativas existentes são migradas à Wiki após publicação confirmada; saídas futuras de ensaio não devem ser versionadas como documentação no repositório público.

## Fontes e evidências

- [scripts/affected-graph.mjs](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/scripts/affected-graph.mjs)
- [scripts/affected-selection.mjs](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/scripts/affected-selection.mjs)
- [scripts/affected-tests.mjs](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/scripts/affected-tests.mjs)
- [scripts/check-design.mjs](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/scripts/check-design.mjs)
- [scripts/check-game-ui.mjs](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/scripts/check-game-ui.mjs)
- [scripts/check-ui.mjs](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/scripts/check-ui.mjs)
- [scripts/install-ci.sh](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/scripts/install-ci.sh)
- [scripts/prepare-acceptance.mjs](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/scripts/prepare-acceptance.mjs)
- [scripts/smoke.mjs](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/scripts/smoke.mjs)
- Cenário existente `tests/scripts/affected-tests.native.mjs:unknown, deleted, empty and unsafe`.

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.
