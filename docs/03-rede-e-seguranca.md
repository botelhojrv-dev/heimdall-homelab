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

## UFW — receita de configuração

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

## Estado ativo do firewall (2026-12-29)

UFW ativo, política `deny (incoming) / allow (outgoing) / deny (routed)`.
Regras em vigor (`sudo ufw status verbose`):

```
To                          Action      From
--                          ------      ----
9090/tcp on tailscale0      ALLOW IN    Anywhere
9090/tcp                    ALLOW IN    192.168.15.0/24
22/tcp                      ALLOW IN    192.168.15.0/24
22/tcp on tailscale0        ALLOW IN    Anywhere
9090/tcp (v6) on tailscale0 ALLOW IN    Anywhere (v6)
22/tcp (v6) on tailscale0   ALLOW IN    Anywhere (v6)
```

SSH e Cockpit aceitam origem apenas da LAN (`192.168.15.0/24`) ou da
interface `tailscale0`. A regra genérica `OpenSSH ALLOW IN Anywhere` que
existia foi removida — com IPv6 global na máquina (`2804:7f0:...`), deixá-la
significaria SSH potencialmente exposto à internet.

O Jellyfin (8096) não tem regra e não responde à LAN; fica atrás do nginx,
que faz proxy no mesmo host.

## Superfície exposta (estado atual)

| Porta | Serviço | Origem permitida |
|---|---|---|
| 22/tcp | SSH | LAN + Tailscale |
| 9090/tcp | Cockpit | LAN + Tailscale |
| 8096/tcp | Jellyfin | apenas local (via nginx) |
| 443/tcp | nginx | local (via tunnel) |

## Verificação da mudança

- `ssh eliric@192.168.15.78 'hostname'` → `heimdall`
- `curl -I https://jellyfin.botelho.works` → `HTTP/2 302` via Cloudflare
- `curl -I http://192.168.15.78:8096` (antes) → recusado após o UFW

## Pendencias

- Aplicar as atualizacoes pendentes e reiniciar (`/var/run/reboot-required`).
- Reavaliar se o Jellyfin deve continuar escutando em `0.0.0.0:8096` ou
  apenas em `127.0.0.1` (hoje o bloqueio e pelo UFW).
