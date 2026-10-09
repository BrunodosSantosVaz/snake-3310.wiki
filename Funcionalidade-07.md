# HTTP, saúde e proteção de respostas

Código documentado `d36b9cea1ffb0b1b75c68d24dcbb864156946c72`. Requisitos: RN-0002, RN-0003.

## Finalidade

Servir jogo e API na mesma origem, com diagnóstico de disponibilidade e respostas controladas.

## Atores

Fastify monta rotas; navegador solicita interface e API; Tsuru verifica api/ready para aceitar a unidade.

## Pré-condições

BASE_PATH é vazio ou sequência normalizada de segmentos minúsculos seguros. WEB_DIR aponta para o build existente.

## Fluxo principal

buildApp registra tratamento de erros e cabeçalhos antes das rotas. health responde 200 sem consultar banco; ready consulta SqlDatabaseProbe e retorna 503 quando indisponível. Static serve o prefixo e redireciona caminho sem barra com 301.

## Validações

CSP limita recursos à aplicação; políticas de conteúdo e enquadramento cobrem sucesso e erros. HSTS é aplicado somente em produção. Dotfiles como .env nunca são servidos.

## Alternativas e erros

Rotas desconhecidas produzem Problem Details 404; erros internos não expõem detalhe do banco ao cliente. Banco indisponível não altera o endpoint de liveness.

## Permissões

Health, ready e placares são públicos por escopo do produto. Não há CORS remoto, rotas privadas ou autorização de contas a configurar.

## Resultados

Respostas estáveis permitem distinguir processo vivo de serviço pronto. O contrato OpenAPI permanece arquivo funcional e sua explicação completa está na referência da Wiki.

## Fontes e evidências

- [src/aplicacao/health.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/d36b9cea1ffb0b1b75c68d24dcbb864156946c72/src/aplicacao/health.ts)
- [src/infra/database/probe.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/d36b9cea1ffb0b1b75c68d24dcbb864156946c72/src/infra/database/probe.ts)
- [src/interface/http/app.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/d36b9cea1ffb0b1b75c68d24dcbb864156946c72/src/interface/http/app.ts)
- [src/interface/http/problem.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/d36b9cea1ffb0b1b75c68d24dcbb864156946c72/src/interface/http/problem.ts)
- [src/interface/http/seguranca/headers.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/d36b9cea1ffb0b1b75c68d24dcbb864156946c72/src/interface/http/seguranca/headers.ts)

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.

## Cenários de verificação relacionados

- `tests/aceite/13-esqueleto-andante/esqueleto.test.ts:CA-1`
- `tests/aceite/13-esqueleto-andante/esqueleto.test.ts:CA-2`
- `src/interface/http/security-headers.test.ts:the game, API, redirect and errors`
- `src/interface/http/app.test.ts:never serves dotfiles`
