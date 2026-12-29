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

## Estado medido do firewall (2026-12-29)

O UFW esta **inativo** no heimdall: `sudo ufw status verbose` devolve
`Estado: inativo`. Confirmado da geladeiravelha:

```
$ curl -I http://192.168.15.78:8096
HTTP/1.1 302 Found
Server: Kestrel
```

Ou seja, Jellyfin (8096), Cockpit (9090) e SSH (22) respondem a qualquer
dispositivo da LAN. A postura atual e a de rede domestica confiavel; a
segmentacao descrita acima nos blocos de UFW e **proposta**, nao estado
em vigor. Ver "Proximos passos".

## Superfície exposta (estado atual)

| Porta | Serviço | Origem permitida |
|---|---|---|
| 22/tcp | SSH | LAN + Tailscale (sem firewall ativo) |
| 9090/tcp | Cockpit | LAN + Tailscale (sem firewall ativo) |
| 8096/tcp | Jellyfin | escuta em 0.0.0.0 — acessivel a qualquer host da LAN |
| 443/tcp | nginx | local (via tunnel) |

## Proximos passos (seguranca)

1. Ativar o UFW no heimdall com as regras de `configs/ufw/regras.md`:

   ```bash
   sudo ufw default deny incoming
   sudo ufw default allow outgoing
   sudo ufw allow from 192.168.15.0/24 to any port 22 proto tcp
   sudo ufw allow in on tailscale0 to any port 22 proto tcp
   sudo ufw allow from 192.168.15.0/24 to any port 9090 proto tcp
   sudo ufw allow in on tailscale0 to any port 9090 proto tcp
   sudo ufw enable
   ```

2. Reavaliar se o Jellyfin deve continuar em `0.0.0.0:8096` (acessivel na
   LAN) ou se basta o proxy do nginx.
3. Confirmar que o acesso externo continua apenas por Cloudflare Tunnel
   (jellyfin.botelho.works) e Tailscale.
