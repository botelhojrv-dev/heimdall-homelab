# 04 — Serviços

## Jellyfin

Instalado como **serviço nativo** (pacote `jellyfin`), sem Docker. Escolha
consciente: menos camadas, menos manutenção.

```bash
systemctl status jellyfin
journalctl -u jellyfin -n 100 --no-pager
```

Escuta em `0.0.0.0:8096` (padrão do pacote) e responde a qualquer host da
LAN — o UFW está inativo no servidor (ver doc 03). A publicação externa
passa pelo nginx, que faz o proxy para `127.0.0.1:8096`.

### Usuários

Criados pela interface administrativa (Configurações → Usuários). Usuários
com acento ou caracteres especiais falharam na criação pela API
(`/Users/New`, `System.ArgumentException`) — usar nomes simples.

## nginx

Front door e reverse proxy. Um virtual host por subdomínio.
O virtual host do Jellyfin está em `/etc/nginx/sites-available/jellyfin`
(symlink em `sites-enabled/jellyfin`); a copia de referencia está em
`configs/nginx/jellyfin.conf`.

```bash
sudo nginx -t
sudo systemctl reload nginx
```

## Cloudflare Tunnel

`cloudflared` rodando como serviço do systemd (`ExecStart=/usr/bin/cloudflared
--no-autoupdate --config /etc/cloudflared/config.yml tunnel run`) e conectado
a um túnel nomeado. A configuração fica em `/etc/cloudflared/config.yml`; as
credenciais, em `~/.cloudflared/<TUNNEL_UUID>.json` (fora do git). O domínio
aponta o subdomínio para o túnel via CNAME.

```bash
systemctl status cloudflared
journalctl -u cloudflared -n 50 --no-pager
```

Configuração de exemplo em `configs/cloudflared/config.example.yml`.
Os hostnames publicados hoje: `botelho.works`, `www.botelho.works` e
`jellyfin.botelho.works` — todos apontando para `http://localhost:80`
(nginx), com catch-all `http_status:404`.

## Cockpit

Administração web em `:9090`, acessível apenas via LAN ou Tailscale.

```bash
systemctl status cockpit.socket
```
