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

## Pré-requisitos

O Caddyfile de produção assume o desafio ACME HTTP-01 (porta 80, sem
configuração extra) para emitir o certificado de
`https://gerador.pedroct.com.br`. Isso só funciona se três camadas
estiverem de pé ao mesmo tempo, e hoje **nem todas estão**:

- **Security list da VCN da Oracle.** Continua fechada para 80/443 — as
  duas portas dão *timeout* de fora, não `refused`, o que indica descarte
  na camada de nuvem, antes de chegar no host.
- **iptables do host.** Este já foi aberto e persistido: 80 e 443 estão
  liberados acima da regra `REJECT`, salvos com `netfilter-persistent`.
  Não é o gargalo atual.
- **DNS.** O registro de `gerador.pedroct.com.br` está **proxiado pelo
  Cloudflare**. Com o proxy ligado, o desafio HTTP-01 termina no
  Cloudflare, não no Caddy deste compose — o certificado não emite como
  o Caddyfile está escrito hoje.

**A estratégia de TLS é uma decisão em aberto**, não um bug deste
repositório:

1. Tirar o registro do proxy (deixar em "somente DNS" no Cloudflare) e
   abrir a security list da VCN. Aí o HTTP-01 funciona exatamente como o
   Caddyfile já assume, sem mudar nada aqui.
2. Manter o proxy ligado e trocar para o desafio DNS-01 com um token da
   API do Cloudflare. Isso exige uma imagem do Caddy com o módulo
   `dns.providers.cloudflare` (a `caddy:2.11-alpine` oficial não traz) e
   muda o `Caddyfile` e o `docker-compose.prod.yml` — não é só variável
   de ambiente.

Enquanto essa decisão não for tomada, o passo de produção abaixo não
emite certificado válido.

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
