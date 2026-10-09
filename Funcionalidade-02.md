# Telas, teclado e pausa

Código documentado `cd5115712481a2727492098ac425309f37e788e1`. Requisitos: RN-0002, RN-0004, RN-0005.

## Finalidade

Permitir navegar entre menu, partida, ranking e instruções com teclado e controles do telefone.

## Atores

Jogador opera botões nativos, teclado e diálogo; MenuUi monta e remove os eventos de interação.

## Pré-condições

HTML contém telas e IDs previstos; mountUi recebe documento e fetcher. Partida só existe depois de Jogar.

## Fluxo principal

Setas ou WASD e 2/4/6/8 direcionam; 5, Espaço ou OK/Enter pausam. C, Esc ou Backspace retornam. Ao perder foco, pausa; ao colidir, abre diálogo com envio, reinício ou menu.

## Validações

Ignora atalhos com Ctrl/Alt/Meta e edição de campos. Enter/Espaço em botões usam ativação nativa sem duplicação. Foco acompanha menu, títulos e apelido.

## Alternativas e erros

Troca de tela limpa temporizador e invalida requisições antigas. destroy remove eventos, fecha diálogo e aborta envio pendente. Resposta antiga não sobrescreve estado novo.

## Permissões

Interações locais não exigem login. O formulário só envia quando diálogo está aberto e a partida terminou.

## Resultados

O usuário vê tela selecionada, estado da partida e mensagens acessíveis. Há verificações automáticas de semântica; não se presume auditoria manual completa de leitores de tela.

## Fontes e evidências

- [src/web/index.html](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/src/web/index.html)
- [src/web/main.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/src/web/main.ts)
- [src/web/ui.ts](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/src/web/ui.ts)

Os caminhos e cenários acima demonstram rastreabilidade; o resultado da execução é conferido na CI do SHA entregue.

## Cenários de verificação relacionados

- `src/web/ui.test.ts:keyboard navigation moves focus`
- `src/web/game-ui.test.ts:leaving the game and destroying`
- `src/web/submission-ui.test.ts:a successful game can submit only once`
