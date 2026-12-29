# Heimdall — Servidor Doméstico (Ubuntu Server 24.04)

Servidor caseiro de mídia, backups e serviços internos, publicado na
internet **sem abertura de portas** no roteador.

## Arquitetura

```mermaid
flowchart LR
  Internet --> CF["Cloudflare Tunnel<br>(cloudflared, systemd)"]
  CF --> N["nginx<br>reverse proxy :443"]
  N --> J["Jellyfin<br>:8096"]
  LAN["LAN (192.168.15.0/24)"] --> N
  LAN --> C["Cockpit :9090"]
  TS["Tailscale (VPN mesh)"] --> |SSH + Cockpit| H["host"]
  TS --> N
```

| Componente | Papel |
|---|---|
| Ubuntu Server 24.04 LTS | Sistema operacional (`/` em SSD, `/srv` em HD) |
| nginx | Front door / reverse proxy por subdomínio |
| Cloudflare Tunnel | Exposição externa sem port forwarding (`/etc/cloudflared/config.yml`) |
| Tailscale | Acesso remoto administrativo (SSH, Cockpit) |
| UFW | Firewall (atualmente inativo; regras propostas em `configs/ufw/regras.md`) |
| Jellyfin | Servidor de mídia, serviço nativo (sem Docker) |
| Cockpit | Administração web na porta 9090 |

## Decisões de projeto

- **Jellyfin nativo, sem Docker.** Menos camadas, menos manutenção e uma
  única coisa para atualizar via `apt`. Docker foi conscientemente evitado;
  `podman-docker` foi avaliado e descartado.
- **Sem port forwarding.** Todo tráfego externo entra por Cloudflare Tunnel
  ou pela VPN mesh do Tailscale. O roteador não expõe porta alguma.
- **Um subdomínio, um virtual host.** Cada serviço publicado em
  `*.botelho.works` tem seu próprio server block no nginx.
- **Sem hibernação.** Os alvos `sleep.target`, `suspend.target`,
  `hibernate.target` e `hybrid-sleep.target` foram mascarados via
  `systemctl mask` para que o servidor não durma enquanto estiver ligado.

## Estrutura do repositório

```
heimdall-homelab/
├── README.md
├── docs/
│   ├── 01-hardware-e-particionamento.md
│   ├── 02-instalacao-ubuntu-server.md
│   ├── 03-rede-e-seguranca.md
│   └── 04-servicos.md
└── configs/
    ├── nginx/jellyfin.botelho.works.conf
    ├── cloudflared/config.example.yml
    └── ufw/regras.md
```

## Segurança da publicação

Todos os valores sensíveis foram substituídos por placeholders:
`<IP_LAN>`, `<TAILNET>`, `<TUNNEL_UUID>`, `<DOMINIO>`. O `.gitignore`
impede a entrada de credenciais e chaves reais.

## Autor

José Ricardo Vega Botelho — [LinkedIn](https://www.linkedin.com/in/josericardo-botelho) ·
[GitHub](https://github.com/botelhojrv-dev)
