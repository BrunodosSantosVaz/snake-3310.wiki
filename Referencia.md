# Referência técnica

API HTTP: GET api/health, GET api/ready, GET/POST api/placares no BASE_PATH. Health independe do banco; ready pode responder 503. Ranking retorna objeto scores; envio válido retorna 201. Erros usam Problem Details. [Contrato OpenAPI](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/docs/api/openapi.yaml) é mantido no código como contrato funcional.

Tabela scores armazena apelido, pontos, UTC e identificador; schema_migrations registra scripts aplicados. Consultas são preparadas, desempate usa horário e ID.

[Comandos do Big Bang](https://github.com/BrunodosSantosVaz/big-bang/wiki/Referencia-CLI) resolvem documentação por aliases do manifesto. Build e comandos reais do sistema estão em [Tecnologia](Tecnologia) e [Operação](Operacao).
