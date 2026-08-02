# gerador-infra

Orquestração do **Gerador**: os dois serviços da aplicação atrás de um Caddy.

| | Onde | Como |
|---|---|---|
| Desenvolvimento | `http://localhost:8080` | `docker compose up --build -d`, construindo de `../api` e `../web` |
| Produção | `https://gerador.pedroct.com.br` (TLS na borda) | `unio-oracle`, imagens do GHCR, `docker-compose.prod.yml`, Caddy em `10.10.10.4:8090` |

Este diretório precisa ser **irmão** de `api/` e `web/` no disco — os contextos de
build do compose de desenvolvimento são `../api` e `../web`.

## Desenvolvimento

```bash
docker info >/dev/null 2>&1 || colima start   # o runtime é Colima, sobe sob demanda
docker compose up --build -d
curl -fsS localhost:8080/api/v1/health
docker compose down && colima stop
```

## Pré-requisitos

O Oracle não recebe tráfego público — nenhum serviço lá escuta em
`0.0.0.0`, e as portas 80/443 do host estão fechadas. O caminho até o
Caddy deste compose é:

```
Navegador → Cloudflare (proxied, Full Strict)
          → VPS Hostinger 92.112.178.252:443
          → Traefik "shared-gateway"  ← termina o TLS com Cloudflare Origin Certificate
          → túnel WireGuard wg0
          → host Oracle 10.10.10.4:8090   ← HTTP puro, rede privada
```

O TLS termina no Traefik da borda, não aqui. `gerador.pedroct.com.br` já
está coberto pelo certificado wildcard `*.pedroct.com.br` que o Traefik
usa para os outros serviços do Oracle (`sonar.pedroct.com.br`,
`sonar-mcp.pedroct.com.br`) — não é preciso emitir nada novo. Por isso o
Caddy deste repositório só fala HTTP puro na porta 80 do contêiner,
publicada em `10.10.10.4:8090` no host.

Publicar o serviço exige uma mudança **no repositório `gateway`**, não
aqui: um `router` e um `service` novos em `traefik/dynamic/conf.yml`, no
molde do `sonarqube-mcp`, apontando para `http://10.10.10.4:8090` e com
o middleware `sec-headers`. O DNS de `gerador.pedroct.com.br` deve
apontar para o Hostinger (a VPS que roda o Traefik da borda), *proxied*
no Cloudflare — não para o Oracle.

Os cabeçalhos de segurança (`Strict-Transport-Security`,
`X-Content-Type-Options`, `X-Frame-Options` etc.) vêm do middleware
`sec-headers` do Traefik, não do Caddy. Uma nuance vale registrar:
`sec-headers` liga `frameDeny: true`, que envia `X-Frame-Options: DENY`.
Isso não afeta o `<iframe srcdoc>` do painel de pré-visualização — `srcdoc`
não é uma resposta HTTP, então o cabeçalho não o alcança — mas bloquearia
um enquadramento same-origin via `src` que viesse a existir no futuro.

## Produção

```bash
ssh unio-oracle
cd ~/gerador-infra
docker compose -f docker-compose.prod.yml pull
docker compose -f docker-compose.prod.yml up -d
```

O `.env` (não versionado) traz a tag **e o digest** de cada imagem.
Imagem nunca é referenciada por `:latest`.

## Por que o Caddy também está no compose de desenvolvimento

O `rewrites()` do `next.config.ts` é gravado no `routes-manifest.json` durante o
`next build` — o destino `127.0.0.1:8000` fica congelado na imagem, e ali dentro
aponta para o próprio contêiner do web. Quem separa `/api/*` do resto, nos dois
ambientes, é o Caddy — o mesmo `Caddyfile`, sem variação entre desenvolvimento e
produção, agora que o TLS saiu daqui. O rewrite continua existindo para o
`pnpm dev` na máquina.
