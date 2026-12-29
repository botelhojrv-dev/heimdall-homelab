# 03 — Rede e segurança

## Desenho

- Roteador da operadora: nenhuma porta redirecionada.
- LAN privada: `192.168.15.0/24`.
- Acesso externo:
  - **Cloudflare Tunnel** para os serviços web publicados.
  - **Tailscale** para SSH e Cockpit.

## Tailscale

Instalado no servidor e nos dispositivos administrativos. A tailnet usa
contas `<TAILNET>`; o servidor entra com `tailscale up`.

```bash
tailscale status
```

A interface `tailscale0` é tratada pelo UFW como rede administrativa.

## UFW

Política padrão: negar tudo o que entra, permitir o que sai.

```bash
sudo ufw default deny incoming
sudo ufw default allow outgoing

# SSH apenas pela LAN e pela Tailscale
sudo ufw allow from 192.168.15.0/24 to any port 22 proto tcp
sudo ufw allow in on tailscale0 to any port 22 proto tcp

# Cockpit (administração web)
sudo ufw allow from 192.168.15.0/24 to any port 9090 proto tcp
sudo ufw allow in on tailscale0 to any port 9090 proto tcp

sudo ufw enable
sudo ufw status verbose
```

## Ping

O ICMP é aceito na LAN, útil para diagnóstico rápido de queda de energia
(quando o servidor não responde ao ping, provavelmente está desligado).

## Superfície exposta

| Porta | Serviço | Origem permitida |
|---|---|---|
| 22/tcp | SSH | LAN + Tailscale |
| 9090/tcp | Cockpit | LAN + Tailscale |
| 8096/tcp | Jellyfin | escuta em 0.0.0.0, bloqueado pelo UFW |
| 443/tcp | nginx | local (via tunnel) |
