# Persistência e migrações SQLite

Código documentado `d36b9cea1ffb0b1b75c68d24dcbb864156946c72`. Requisitos: RN-0001, RN-0003, RN-0005.

## Finalidade

Persistir placares em um único arquivo leve, sem servidor PostgreSQL ou serviço de banco separado.

## Atores

Adaptador DatabaseSync de node:sqlite serializa operações; migrate aplica scripts SQL versionados do projeto.

## Pré-condições

Arquivo persistente fora de dist, diretório privado e permissão de escrita do processo; SQLite real também é usado nos testes.

## Fluxo principal

Inicializa modo defensivo, extensões desativadas, timeout de cinco segundos, WAL e synchronous FULL. Queries preparadas ligam parâmetros; transação usa BEGIN IMMEDIATE e fila serial. Migrações NNNN_nome.sql ordenadas registram schema_migrations dentro da mesma transação.

## Validações

Dados aceitos como parâmetros têm tipos suportados, datas viram ISO. query aceita uma instrução e recusa cauda adicional; exec múltiplo é reservado a scripts de migração confiados.

## Alternativas e erros

Falha de migração faz rollback e informa nome do script; segunda execução é idempotente. close é idempotente e espera fila. Não copie apenas arquivo principal enquanto WAL estiver ativo.

## Permissões

Somente backend toca arquivo, com diretório 0700 e processo restrito. SQL vindo de visitante não é executado nem concatenado; não há conta de banco remota.

## Resultados

Ranking sobrevive ao reinício com PVC. Backup consistente usa API SQLite, snapshots cifrados e teste de restauração local; perda total do host ainda depende de custódia externa não comprovada.

## Fontes e evidências

- [migrations/0001_create_scores.sql](https://github.com/BrunodosSantosVaz/snake-3310/blob/d36b9cea1ffb0b1b75c68d24dcbb864156946c72/migrations/0001_create_scores.sql)
- [src/infra/database/db.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/d36b9cea1ffb0b1b75c68d24dcbb864156946c72/src/infra/database/db.ts)
- [src/infra/database/migrations.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/d36b9cea1ffb0b1b75c68d24dcbb864156946c72/src/infra/database/migrations.ts)
- [src/interface/migrate.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/d36b9cea1ffb0b1b75c68d24dcbb864156946c72/src/interface/migrate.ts)

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.

## Cenários de verificação relacionados

- `tests/migracoes/migracoes.test.ts:rodam do zero, em ordem`
- `tests/migracoes/migracoes.test.ts:uma migração que falha no meio`
- `src/infra/database/db.test.ts:binds $n natively`
- `src/infra/database/persistence.test.ts:real file preserves ranking`
