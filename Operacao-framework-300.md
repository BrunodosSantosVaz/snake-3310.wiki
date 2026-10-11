# Atualização do framework para Big Bang 3.0.0

## Estado e escopo

Proposta no [PR #87](https://github.com/BrunodosSantosVaz/snake-3310/pull/87), parte do [piloto #259](https://github.com/BrunodosSantosVaz/big-bang/issues/259). A dependência oficial passa de 2.0.1 para 3.0.0; a aplicação continua 0.1.0. Permanecem Flash, epic-branch, Tsuru ARM64, URLs de hom/produção, comandos da aplicação, labels legadas e painéis 25/26/27. A atualização isolada não ativa grouping nem autonomous.

## Documentação funcional

O atualizador preservou o manifesto do projeto, mas a regeneração mudou 29 fontes cobertas por [SNAKE-12](Funcionalidade-12). O bloqueio foi reproduzido por `bb docs validate` e pela CI documental; [#290](https://github.com/BrunodosSantosVaz/big-bang/issues/290) acompanha a correção deste consumidor e [#291](https://github.com/BrunodosSantosVaz/big-bang/issues/291) acompanha o achado no framework. A proposta revisa o fluxo e os limites da atualização antes de renovar os hashes; não dispensa nem enfraquece o check.

## Evidências de verificação

O atualizador oficial conferiu SHA-256 e atestação da release 3.0.0. Na worktree própria, Node 24.18.1 executou lint, tipos, 135 testes de unidade/integração, 13 testes de aceite, arquitetura, cobertura e build com sucesso. Os testes de cobertura passaram em 128 cenários. Esses resultados verificam a integração da aplicação; não representam nova homologação ou publicação em produção. A suíte interna do framework é evidência separada de sua release oficial.

O SHA final, a CI e a revisão independente ficam no PR #87. A proposta documental é enviada com `bb docs write` e `bb docs propose`; o manifesto fixa base e commit da Wiki. A publicação oficial será feita pelo Claude após a revisão e o merge, sem force e conferindo o HEAD concorrente.

## Snapshot e volta

Antes da atualização foram preservados configuração, AGENTS, manifesto, controles, labels, os 35 cartões dos painéis, variáveis públicas, metadados de segredos e um bundle das refs, em diretório local protegido cujo identificador está na issue #259. Nenhum valor de segredo foi lido ou incluído.

A volta foi ensaiada numa worktree independente, revertendo localmente o commit de atualização sem push: a árvore retornou exatamente à develop original 95554634a39d35ccc6ebce819725c752cace2e65; bb verificar e bb documentacao validar passaram. O PR de atualização foi preservado. Se a atualização já estiver mesclada, a reversão precisa de PR revisado e CI; não se usa reset, force ou remoção de tags.

## Próximas partes do piloto

Depois do merge revisado desta atualização: config → board → workflow → labels, com um PR por parte, dry-run, snapshot próprio e volta em ordem inversa. O quadro antigo não é arquivado pela IA. Produção continua exigindo aprovação do dono no ambiente; PROJECT_TOKEN e o TSURU_TOKEN do novo ambiente serão fornecidos pelo dono fora da conversa. A migração deve parar se aparecer divergência.
