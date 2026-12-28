# 04 — Serviços

## Jellyfin

Instalado como **serviço nativo** (pacote `jellyfin`), sem Docker. Escolha
consciente: menos camadas, menos manutenção.

```bash
systemctl status jellyfin
journalctl -u jellyfin -n 100 --no-pager
```

Escuta em `127.0.0.1:8096`, exposto apenas pelo nginx.

### Usuários

Criados pela interface administrativa (Configurações → Usuários). Usuários
com acento ou caracteres especiais falharam na criação pela API
(`/Users/New`, `System.ArgumentException`) — usar nomes simples.

## nginx

Front door e reverse proxy. Um virtual host por subdomínio. Ver
`configs/nginx/jellyfin.botelho.works.conf`.

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## Cloudflare Tunnel

`cloudflared` rodando como serviço do systemd e conectado a um túnel
nomeado. O domínio aponta o subdomínio para o túnel via CNAME.

```bash
systemctl status cloudflared
journalctl -u cloudflared -n 50 --no-pager
```

Configuração de exemplo em `configs/cloudflared/config.example.yml`.

## Cockpit

Administração web em `:9090`, acessível apenas via LAN ou Tailscale.

```bash
systemctl status cockpit.socket
```
