# 02 — Instalação do Ubuntu Server 24.04

## Passos

1. Imagem oficial do Ubuntu Server 24.04 LTS gravada em pendrive.
2. Instalação mínima (sem snap de servidor gráfico), OpenSSH habilitado.
3. Usuário administrativo `eliric` criado durante o instalador.
4. Particionamento: `/` no SSD; `/srv` montado no HD (ver doc 01).
5. Atualização inicial:

   ```bash
   sudo apt update && sudo apt full-upgrade -y
   ```

## Pós-instalação

```bash
sudo hostnamectl set-hostname heimdall
sudo timedatectl set-timezone America/Sao_Paulo
```

## Sem suspensão

O servidor precisa ficar acordado para o agendamento e para o acesso remoto.
Os alvos de suspensão foram mascarados:

```bash
sudo systemctl mask sleep.target suspend.target hibernate.target hybrid-sleep.target
```

Para conferir:

```bash
systemctl list-unit-files | grep -E 'sleep|suspend|hibernate'
```

## Comportamento esperado em queda de energia

A máquina **não** religa sozinha após uma queda de luz — escolha
deliberada, serve como sinal de que houve falha na rede elétrica. Não há
configuração de *Restore on AC Power Loss* no firmware.
