# Build, contratos e distribuição

Código documentado `cd5115712481a2727492098ac425309f37e788e1`. Requisitos: RF-ENTREGA.

## Finalidade

Compilar jogo e API em imagem única, mantendo banco em volume persistente independente do build.

## Atores

Mantenedor usa npm, TypeScript, Vite e Docker; CI verifica empacotamento e Tsuru publica o mesmo digest por ambiente.

## Pré-condições

Node 24.18.1 fixado, lockfile npm íntegro, plataforma linux/arm64 e volume /data pertencente ao UID 1000.

## Fluxo principal

tsc emite servidor e Vite gera web; Docker usa estágios com base fixada por digest e processo não root. Compose define app e migração no mesmo volume. Produção Tsuru migra na inicialização antes de escutar.

## Validações

Dependências de execução são Fastify e @fastify/static. PostgreSQL, pg e PGlite não integram runtime. OpenAPI descreve health, ready e placares. Fixture HTML do protótipo é mantida porque teste nativo valida sua segurança.

## Alternativas e erros

Falha de compilação ou migração reprova empacotamento/saúde. Smoke exige resposta correta no prefixo; um health vivo não substitui ready. Não cria novo digest nesta manutenção documental.

## Permissões

Imagem roda UID 1000 sem segredo incorporado; volume tem permissão restrita. Operador configura ambiente, proxy e backup; publicações exigem autorização e portões da esteira.

## Resultados

Artefato vigente é v0.1.0 e o digest é preservado. Lockfile fixa dependências transitivas; teste de empacotamento e operações anteriores são evidências, sem alegar novo deploy ou ensaio nesta migração.

## Fontes e evidências

- [.dependency-cruiser.cjs](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.dependency-cruiser.cjs)
- [.dockerignore](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/.dockerignore)
- [Dockerfile](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/Dockerfile)
- [deploy/app.env.example](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/deploy/app.env.example)
- [deploy/compose.yaml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/deploy/compose.yaml)
- [docs/api/openapi.yaml](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/docs/api/openapi.yaml)
- [docs/prototipos/fundacao/index.html](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/docs/prototipos/fundacao/index.html)
- [eslint.config.js](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/eslint.config.js)
- [package-lock.json](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/package-lock.json)
- [package.json](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/package.json)
- [src/tsconfig.build.json](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/src/tsconfig.build.json)
- [src/web/tsconfig.json](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/src/web/tsconfig.json)
- [tsconfig.json](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/tsconfig.json)
- [vite.config.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/vite.config.ts)
- [vitest.config.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/vitest.config.ts)

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.

## Cenários de verificação relacionados

- `tests/empacotamento/smoke.test.ts:native smoke works without npm dependencies`
- `tests/scripts/prototype-ranking.native.mjs:prototype renders a hostile nickname`
