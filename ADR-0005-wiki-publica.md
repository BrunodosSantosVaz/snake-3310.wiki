# ADR-0005-wiki-publica · Wiki pública e manutenção

## Decisão e origem

Dono solicitou centralização integral da documentação de repositórios públicos na GitHub Wiki, com cobertura do código real, revisão independente, publicação confirmada e preservação dos procedimentos privados. Também autorizou Flash nos três projetos. Esta decisão não introduz dependência de execução.

## Implementação

Instalar release oficial Big Bang 2.0.0, preservar configuração e artefato 0.1.0, propor e revisar Wiki em branch própria, publicar por fast-forward e só depois retirar documentos antigos. README permanece entrada breve; contratos, recursos, instruções IA, licenças e templates ficam no código.

## Consequências

Históricos de código e Wiki são separados e fixados no manifesto. Concorrência bloqueia publicação; cobertura ou links incompletos bloqueiam entrega, inclusive Flash. Painéis públicos recebem somente leitura; Discussions tem post inicial idempotente. Social preview pronto requer confirmação de upload.

## Evidência

Issue [#79](https://github.com/BrunodosSantosVaz/snake-3310/issues/79), PR [#80](https://github.com/BrunodosSantosVaz/snake-3310/pull/80), código `cd5115712481a2727492098ac425309f37e788e1`. Framework instalado oficialmente; publicação e resultado da CI são registrados no ciclo, sem alegar etapas ainda não executadas.
