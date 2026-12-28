# 01 — Hardware e particionamento

## Máquina

| Item | Valor |
|---|---|
| Hostname | `heimdall` |
| Usuário administrativo | `eliric` |
| IP na LAN | `<IP_LAN>` (reservado no DHCP do roteador) |

## Discos

Partição `/` em SSD e `/srv` em HD, separadas de propósito: o sistema e os
serviços ficam no disco rápido; os dados de mídia, no disco grande.

```
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINT,MODEL
```

```
sda            SSD    -> /        (sistema, serviços)
sdb            HD     -> /srv     (mídia, backups)
```

## Por que separar `/srv`

- O HD pode ser trocado ou crescido sem reinstalar o sistema.
- Backup do sistema (pequeno, em SSD) e dos dados (grande, em HD) ficam
  independentes.
- Evita encher a raiz com arquivos de mídia e derrubar o servidor.
