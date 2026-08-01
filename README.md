# gerador-infra

Orquestração do **Gerador**: os dois serviços da aplicação atrás de um Caddy.

| | Onde | Como |
|---|---|---|
| Desenvolvimento | `http://localhost:8080` | `docker compose up --build -d`, construindo de `../api` e `../web` |
| Produção | `https://gerador.pedroct.com.br` | `unio-oracle`, imagens do GHCR, `docker-compose.prod.yml` |

Este diretório precisa ser **irmão** de `api/` e `web/` no disco — os contextos de
build do compose de desenvolvimento são `../api` e `../web`.

## Desenvolvimento

```bash
docker info >/dev/null 2>&1 || colima start   # o runtime é Colima, sobe sob demanda
docker compose up --build -d
curl -fsS localhost:8080/api/v1/health
docker compose down && colima stop
```

## Produção

```bash
ssh unio-oracle
cd ~/gerador-infra
docker compose -f docker-compose.prod.yml pull
docker compose -f docker-compose.prod.yml up -d
```

O `.env` (não versionado) traz `DOMINIO`, e a tag **e o digest** de cada imagem.
Imagem nunca é referenciada por `:latest`.

## Por que o Caddy também está no compose de desenvolvimento

O `rewrites()` do `next.config.ts` é gravado no `routes-manifest.json` durante o
`next build` — o destino `127.0.0.1:8000` fica congelado na imagem, e ali dentro
aponta para o próprio contêiner do web. Quem separa `/api/*` do resto, nos dois
ambientes, é o Caddy. O rewrite continua existindo para o `pnpm dev` na máquina.
