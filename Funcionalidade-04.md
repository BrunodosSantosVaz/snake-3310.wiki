# Ranking público e desempate

Código documentado `cd5115712481a2727492098ac425309f37e788e1`. Requisitos: RN-0001.

## Finalidade

Consultar os maiores placares publicados e exibir uma lista curta adequada à tela do telefone.

## Atores

Jogador consulta; ListRanking usa ScoreRepository; SqlScoreRepository lê SQLite e o navegador formata a resposta.

## Pré-condições

Tabela scores foi migrada e API está acessível sob o BASE_PATH configurado, sem parâmetros de consulta.

## Fluxo principal

GET api/placares retorna objeto scores com até dez entradas. SQL ordena pontos decrescentes, horário crescente por julianday e ID para empate; a interface mostra até cinco e formata números em pt-BR.

## Validações

parseRanking aceita somente estrutura esperada com apelidos string e pontos numéricos. Linhas são criadas com textContent, createElement e replaceChildren.

## Alternativas e erros

Sem registros retorna lista vazia. Erro de transporte ou resposta inválida apresenta falha e permite repetir; identificador de requisição impede sobrescrita por consulta antiga.

## Permissões

Ranking e apelidos são públicos. Não existem placares privados, autenticação ou filtro por usuário; nenhuma consulta SQL é feita pelo navegador.

## Resultados

Entrega ranking global determinístico. A API expõe dez posições conforme RN-0001; a tela mostra cinco por capacidade visual, diferença explicitamente documentada.

## Fontes e evidências

- [src/aplicacao/ranking.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/src/aplicacao/ranking.ts)
- [src/dominio/ranking.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/src/dominio/ranking.ts)
- [src/infra/database/score-repository.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/src/infra/database/score-repository.ts)
- [src/web/ranking.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/src/web/ranking.ts)

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.

## Cenários de verificação relacionados

- `tests/aceite/13-esqueleto-andante/esqueleto.test.ts:CA-3`
- `tests/aceite/13-esqueleto-andante/esqueleto.test.ts:CA-4`
- `src/infra/database/score-repository.test.ts:returns the highest scores first`
- `src/web/ranking.test.ts:shows only the first five`
