# Piloto de migração para Big Bang v3

## Ordem e estado

[Autorização e registros #259](https://github.com/BrunodosSantosVaz/big-bang/issues/259): Codex trabalha no snake-3310 e Antigravity no screenfakecam; revisão cruzada em sessão limpa. Config → board → workflow → labels, cada parte com PR para develop, dry-run, snapshot protegido, volta testada e checks verdes no SHA aprovado. A parte seguinte só começa após o merge da anterior.

A atualização oficial do framework foi mesclada pelo [PR #87](https://github.com/BrunodosSantosVaz/snake-3310/pull/87), merge 985a49c7. Aplicação permanece 0.1.0, framework instalado 3.0.0. A correção de [#292](https://github.com/BrunodosSantosVaz/big-bang/issues/292) está na develop do framework, merge 0eadd0810229c2884ad4692a299a4968f372d9f4; o dono autorizou executar seu CLI de uma worktree externa com --root. Isso não instala uma release nova, não edita a dependência .bigbang do cliente e não muda seu checksum.

## Parte config

Converte as chaves para inglês, explicitando workflow.model=epic-branch, board.model=three-boards e board.labels=legacy. Flash, painéis 25/26/27, URLs, Tsuru ARM64, caminhos de artefato e comandos permanecem iguais. Remove as três linhas da citação herdada do framework em AGENTS.md e preserva o bloco gerado e a seção Projeto. bb generate não precisou mudar arquivos gerados.

Foi mostrado e executado bb migrate config --dry-run --snapshot com um novo arquivo config-fixed-292.json. A escrita real criou o snapshot antes de alterar arquivos, em diretório local protegido com permissão 0600. A comparação semântica das configurações passou; a comparação da árvore .bigbang confirmou ausência de mudanças.

A volta foi testada em cópia isolada com o snapshot real: primeiro --rollback --dry-run e depois --rollback restauraram bigbang.toml e AGENTS.md exatamente. A worktree real conserva a proposta normalizada. Se a parte já estiver mesclada, a volta precisa de novo PR revisado; não se usa reset, force ou exclusão de tags.

A CI e a revisão independente do PR fornecem os resultados atuais da aplicação. A documentação foi revista antes de renovar os hashes de AGENTS.md/bigbang.toml; demais fontes do sistema permanecem iguais. A Wiki é proposta com bb docs write/propose; o Claude publica a documentação oficial, sem force.

## Próximas partes e limites

Board, workflow, labels e autonomous ainda não executados. O mapeamento do quadro deve usar evidências por cartão, preservando histórico e painéis antigos; ausência de prova não permite inventar Done. Workflow exige contrato autonomy.toml, bb autonomy check e controles autorizados; secrets são fornecidos pelo dono fora da conversa. Production continua exigindo aprovação do dono pela interface. Cada divergência interrompe a migração, com volta e relato.
