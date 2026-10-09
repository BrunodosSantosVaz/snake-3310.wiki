# Partida e pontuação

Código documentado `cd5115712481a2727492098ac425309f37e788e1`. Requisitos: RN-0004.

## Finalidade

Oferecer uma partida local da cobrinha, com deslocamento discreto e pontuação por alimento.

## Atores

O jogador escolhe direções; o motor puro recebe estado e fonte de aleatoriedade da interface.

## Pré-condições

Uma nova partida começa em grade de 21×13, três segmentos, direção direita e zero pontos.

## Fluxo principal

newGame sorteia alimento entre células livres; turnGame registra direção; stepGame avança a cada 180 ms, cresce ao comer e soma sete pontos.

## Validações

Não aceita reversão, inclusive duas teclas entre ticks. Parede e qualquer segmento ocupado encerram a partida. Alimento nunca nasce sobre a cobra.

## Alternativas e erros

Grade completamente ocupada encerra sem consultar aleatoriedade. Estados pausado ou encerrado não avançam; reiniciar cria estado novo.

## Permissões

O motor não usa rede, banco, conta ou privilégios; o jogador controla apenas sua sessão no navegador.

## Resultados

Retorna estado imutável com cobra, alimento, direção, pontos e situação. Não há níveis, velocidade variável ou colisão com passagem pelas bordas.

## Fontes e evidências

- [src/web/game.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/src/web/game.ts)

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.

## Cenários de verificação relacionados

- `src/web/game.test.ts:starts at the prototype position`
- `src/web/game.test.ts:rapid turns cannot reverse`
- `src/web/game.test.ts:a full board finishes`
