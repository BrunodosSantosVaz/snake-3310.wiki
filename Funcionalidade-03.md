# Renderização e identidade

Código documentado `d36b9cea1ffb0b1b75c68d24dcbb864156946c72`. Requisitos: RN-0004.

## Finalidade

Apresentar o jogo com estética Nokia 3310, pixels legíveis e identidade visual aprovada.

## Atores

Canvas desenha o estado; HTML apresenta pontos e mensagens; CSS usa contrato de tokens e ícone da marca.

## Pré-condições

Canvas e contexto 2D existem, tokens --cor-tela e --cor-pixel estão disponíveis e dimensões acompanham o desenho.

## Fluxo principal

drawGame limpa a tela, desativa suavização, desenha bordas, segmentos de quatro pixels e alimento. styles.css aplica layout responsivo e textos vêm de texts.ts.

## Validações

Cores e espaçamentos seguem docs/design/tokens.css. Pontos e status permanecem texto HTML; canvas tem alternativa semântica.

## Alternativas e erros

Contexto 2D ausente retorna sem desenho. Estados vazio, carregando, erro e sucesso têm textos definidos; falhas de rede não são confundidas com ranking vazio.

## Permissões

Renderização não interpreta apelidos como HTML nem depende de fonte, script ou imagem remota de terceiros.

## Resultados

Produz interface retrô e recursos locais. SVGs e tokens permanecem no código por serem contratos e recursos de build, enquanto capturas demonstrativas ficam somente na Wiki.

## Fontes e evidências

- [docs/design/icone.svg](https://github.com/BrunodosSantosVaz/snake-3310/blob/d36b9cea1ffb0b1b75c68d24dcbb864156946c72/docs/design/icone.svg)
- [docs/design/logo.svg](https://github.com/BrunodosSantosVaz/snake-3310/blob/d36b9cea1ffb0b1b75c68d24dcbb864156946c72/docs/design/logo.svg)
- [docs/design/tokens.css](https://github.com/BrunodosSantosVaz/snake-3310/blob/d36b9cea1ffb0b1b75c68d24dcbb864156946c72/docs/design/tokens.css)
- [src/web/canvas.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/d36b9cea1ffb0b1b75c68d24dcbb864156946c72/src/web/canvas.ts)
- [src/web/public/icone.svg](https://github.com/BrunodosSantosVaz/snake-3310/blob/d36b9cea1ffb0b1b75c68d24dcbb864156946c72/src/web/public/icone.svg)
- [src/web/styles.css](https://github.com/BrunodosSantosVaz/snake-3310/blob/d36b9cea1ffb0b1b75c68d24dcbb864156946c72/src/web/styles.css)
- [src/web/texts.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/d36b9cea1ffb0b1b75c68d24dcbb864156946c72/src/web/texts.ts)
- Cenário existente `tests/aceite/28-partida-completa/browser.test.ts:CA-8`.

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.
