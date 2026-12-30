# LAB-02 — Título do laboratório

## Objetivo
atualizar o sistema e instalar ferramentas de administração.
## Pré-requisitos

## Conceitos

## Procedimento

```bash
sudo apt update
apt list --upgradable
sudo apt full-upgrade
sudo apt install --no-install-recommends \
  openssh-server curl wget git vim nano htop tree \
  dnsutils iproute2 traceroute tcpdump rsync
```

Reinicie se o kernel ou componentes essenciais tiverem sido atualizados:

```bash
sudo reboot
```

Após reconectar:

```bash
uname -r
systemctl --failed
df -h
free -h
```
## Resultado esperado

## Resultado obtido

## Troubleshooting
 se houver erro de repositório, verifique conectividade, DNS, data/hora e arquivos em `/etc/apt/sources.list*`. Não misture repositórios de releases diferentes.
## Evidências

## Aprendizados
