# Inicialização e configuração

Código documentado `cd5115712481a2727492098ac425309f37e788e1`. Requisitos: RN-0002, RN-0003.

## Finalidade

Abrir a porta HTTP somente depois de preparar o banco persistente do ambiente correto.

## Atores

readConfig interpreta ambiente; startServer monta banco, migrações e Fastify; main coordena sinais e encerramento.

## Pré-condições

Node 24.18.1 é a versão fixada; PORT válido, BASE_PATH normalizado e SQLITE_PATH durável são fornecidos.

## Fluxo principal

Configura padrões de porta 8080 e diretório web dist/web, converte caminhos em absolutos, aplica umask 077, abre banco, migra o mesmo arquivo montado e somente então escuta.

## Validações

Recusa porta inválida, banco vazio, :memory:, URI file e banco dentro de dist. Proxy aceita IPs individuais, sem hostname, porta ou CIDR.

## Alternativas e erros

Falha de migração ou inicialização fecha aplicação e banco e não abre porta. Encerramento é memoizado para evitar fechar duas vezes; sinais interrompem serviço ordenadamente.

## Permissões

Variáveis operacionais são configuradas por mantenedor autorizado. Valores reais e segredos não são publicados na Wiki ou nos exemplos.

## Resultados

Entrega serviço pronto e fechamento previsível. O ambiente Tsuru usa /data/snake.sqlite, diferente do padrão /data/scores.sqlite da imagem; runbook destaca essa diferença.

## Fontes e evidências

- [src/infra/config.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/src/infra/config.ts)
- [src/interface/main.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/src/interface/main.ts)
- [src/interface/startup.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/src/interface/startup.ts)
- Cenário existente `src/interface/startup.test.ts:startup migrates`.

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.
