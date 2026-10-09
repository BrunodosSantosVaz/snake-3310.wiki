# Ambiente e configuração

Variáveis operacionais: `PORT`, `BASE_PATH`, `SQLITE_PATH`, `WEB_DIR`, `NODE_ENV`, `TRUSTED_PROXY_IPS`. Consulte [Inicialização](Funcionalidade-09) para validações e padrões. No Tsuru, BASE_PATH diferencia hom/produção e SQLITE_PATH=/data/snake.sqlite aponta para PVC. PORT positivo; NODE_ENV=production aplica HSTS; WEB_DIR contém somente build público. Valores de proxy são IPs reais do último salto e não são publicados. [Exemplo funcional](https://github.com/BrunodosSantosVaz/snake-3310/blob/cd5115712481a2727492098ac425309f37e788e1/deploy/app.env.example) mantém chaves sem valores sensíveis.

Configuração do framework fica em bigbang.toml revisado. Instruções na Wiki são referência, não autorização para executar comandos. [Operação](Operacao) registra fluxo de publicação e recuperação.
