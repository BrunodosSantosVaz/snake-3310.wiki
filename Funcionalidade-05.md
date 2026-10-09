# Envio e validação de placar

Código documentado `d36b9cea1ffb0b1b75c68d24dcbb864156946c72`. Requisitos: RN-0005.

## Finalidade

Publicar o resultado de uma partida encerrada mediante apelido, sem cadastro ou senha.

## Atores

Jogador preenche o diálogo; SubmitScore valida domínio e pede gravação ao ScoreWriter do servidor.

## Pré-condições

Diálogo aberto com partida encerrada e estado idle; API aceita JSON dentro do limite de 1.024 bytes.

## Fluxo principal

Interface valida apelido, desabilita campos durante envio e faz POST api/placares. Servidor aceita exatamente nickname e points, grava com horário UTC e retorna 201 com os dois campos.

## Validações

Apelido exige três a doze letras ou números Unicode. Pontos são inteiros entre zero e 1.890 e múltiplos de sete. Campos extras, coerção numérica e querystring são recusados. Lista local de fragmentos bloqueados usa normalização de caso e acentos.

## Alternativas e erros

400 solicita correção, 429 informa limite e outros erros permitem tentar novamente. Após 201 não há segundo envio pelo mesmo diálogo. Abortar na interface não desfaz gravação já aceita pelo servidor.

## Permissões

Não há conta nem comprovação criptográfica da partida. Qualquer cliente pode enviar valor plausível dentro do esquema; o limite de frequência reduz abuso, mas não constitui sistema antifraude.

## Resultados

Placar válido aparece no ranking público. O filtro de apelidos pode produzir falso positivo; não há moderação administrativa, autenticação ou idempotência de rede implementadas.

## Fontes e evidências

- [src/aplicacao/submit-score.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/d36b9cea1ffb0b1b75c68d24dcbb864156946c72/src/aplicacao/submit-score.ts)
- [src/dominio/score-submission.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/d36b9cea1ffb0b1b75c68d24dcbb864156946c72/src/dominio/score-submission.ts)

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.

## Cenários de verificação relacionados

- `src/interface/http/submit-score.test.ts:201 stores once in SQLite`
- `src/interface/http/submit-score.test.ts:strict JSON validation rejects`
- `src/web/submission-ui.test.ts:failure %s allows retry`
