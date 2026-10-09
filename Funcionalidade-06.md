# Limite de envios e IP confiável

Código documentado `cd5115712481a2727492098ac425309f37e788e1`. Requisitos: RN-0006.

## Finalidade

Conter abuso no envio de placares sem confiar em cabeçalhos fornecidos diretamente pelo visitante.

## Atores

ScoreLimit mantém contadores locais; servidor identifica socket e o proxy autorizado fornece X-Snake-Client-IP saneado.

## Pré-condições

trustProxy permanece false; TRUSTED_PROXY_IPS contém somente IPs individuais explicitamente aprovados, no máximo 64.

## Fluxo principal

onRequest contabiliza tentativas antes da validação. Cada IP tem cinco tentativas numa janela fixa de sessenta segundos. Ao exceder, responde 429 e Retry-After.

## Validações

IPv4 mapeado em IPv6 é normalizado. Cabeçalho próprio só vale para peer confiado e um IP válido. X-Forwarded-For nunca participa; IP inválido, múltiplo ou sem confiança usa socket.

## Alternativas e erros

Mapa limita 4.096 contadores, expira sob demanda e recusa novos IPs quando saturado sem liberar bloqueados. Reinício zera contadores; não há coordenação entre réplicas.

## Permissões

Configuração do último salto exige mantenedor autorizado; visitante não escolhe o IP usado pelo limite. IPs ficam no mapa em memória, não na tabela de placares.

## Resultados

Fornece proteção por instância, com testes de saturação, cabeçalhos falsos e normalização. A implantação atual usa uma réplica; escalabilidade horizontal exige decisão e implementação adicionais.

## Fontes e evidências

- [src/infra/ip.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/src/infra/ip.ts)
- [src/interface/http/seguranca/client-ip.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/src/interface/http/seguranca/client-ip.ts)
- [src/interface/http/seguranca/score-limit.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/src/interface/http/seguranca/score-limit.ts)
- Cenário existente `src/interface/http/seguranca/score-limit.test.ts:ScoreLimit`.

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.
