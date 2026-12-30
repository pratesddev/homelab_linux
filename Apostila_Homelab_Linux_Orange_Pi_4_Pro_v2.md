# HOMELAB LINUX COM ORANGE PI 4 PRO
## Apostila prática de Linux, redes e infraestrutura

**Versão:** 1.0  
**Plataforma:** Orange Pi 4 Pro – 4 GB RAM – microSD 64 GB  
**Sistema recomendado:** imagem específica para a placa, preferencialmente Armbian Server  
**Trilha:** Inicial, Intermediário e Avançado  
**Estrutura:** 30 laboratórios progressivos

---

## Apresentação

Esta apostila orienta a construção de um laboratório doméstico de administração Linux usando o Orange Pi 4 Pro como servidor ARM64. O treinamento começa com instalação e comandos essenciais e evolui para administração de serviços, redes, segurança, automação, containers e observabilidade.

O objetivo não é apenas memorizar comandos: é aprender a planejar mudanças, executar procedimentos, validar resultados, diagnosticar falhas e documentar evidências — práticas fundamentais na operação de servidores.

### Perfil do equipamento

- Placa: Orange Pi 4 Pro, SoC Allwinner A733.
- Memória: 4 GB.
- Armazenamento inicial: microSD de 64 GB.
- Uso: servidor sem interface gráfica (*headless*), preferencialmente conectado por Ethernet.
- Acesso administrativo: SSH a partir de outro computador.

### Limites e cuidados

1. A imagem do sistema precisa ser específica para **Orange Pi 4 Pro / A733**. Não use imagens destinadas ao Orange Pi 4, 4 LTS ou outras placas.
2. O suporte Armbian para esta placa é classificado como **Community**. Verifique a página da placa e as notas da imagem antes de gravar.
3. O microSD é adequado para começar, mas não é ideal para cargas intensivas de escrita. Faça backup da configuração e considere SSD/NVMe compatível em uma etapa futura.
4. Com 4 GB de RAM, priorize serviços leves e poucos containers simultâneos. Não planeje várias máquinas virtuais completas.
5. Não exponha SSH, painéis administrativos ou serviços de laboratório diretamente à internet. Mantenha o ambiente na LAN.
6. Os comandos devem ser executados com atenção. `rm`, `mkfs`, `dd`, `fdisk`, `parted`, `iptables` e alterações de rede podem causar perda de dados ou indisponibilidade.
7. Antes de praticar firewall ou rede, mantenha acesso local por HDMI/teclado ou outra forma de recuperação.

### Dimensionamento inicial sugerido

| Recurso | Planejamento |
|---|---|
| RAM | Reservar capacidade para o sistema e manter serviços leves; monitorar com `free -h` e `htop` |
| Swap | Não criar automaticamente sem verificar a imagem e o armazenamento; se necessário, usar swap moderada e monitorar desgaste do microSD |
| Disco | Manter espaço livre; separar dados de serviços de arquivos de sistema quando possível |
| Rede | Ethernet e reserva DHCP no roteador |
| Serviços simultâneos | Começar com 1–2 serviços; ampliar medindo RAM, CPU e disco |

A distribuição real de RAM varia conforme kernel, serviços e cache. Não trate valores estimados como limites fixos.

---

# Como utilizar a apostila

Para cada laboratório:

1. Leia o objetivo e os conceitos.
2. Confira os pré-requisitos e o risco.
3. Execute os passos em sequência.
4. Registre comandos e saídas relevantes.
5. Faça os exercícios sem copiar a solução.
6. Simule o troubleshooting em ambiente controlado.
7. Só avance quando os critérios de aceite forem atendidos.

**Modelo de registro por laboratório**

- Data:
- Estado inicial:
- Alterações realizadas:
- Comandos executados:
- Resultado esperado:
- Resultado obtido:
- Erros encontrados e diagnóstico:
- Evidências (saídas, capturas ou arquivos):
- O que aprendi:
- Próxima ação:

---

# TRILHA 1 — NÍVEL INICIAL
## Fundamentos Linux e operação básica de servidor
**Laboratórios 01 a 10 | Carga sugerida: 25–30 horas**

### Competências ao final do nível

- Instalar e identificar uma distribuição Linux ARM64.
- Operar o terminal e navegar no filesystem.
- Manipular arquivos, diretórios e fluxos de dados.
- Administrar usuários, grupos e permissões.
- Instalar pacotes e consultar documentação.
- Entender processos, serviços e logs básicos.
- Realizar inventário e diagnóstico inicial.

---

## LAB-01 — Instalação e primeiro boot


![Arquitetura do homelab](assets/arquitetura-homelab.png)

*Figura: Arquitetura do homelab. A saída é ilustrativa; valide os valores no seu equipamento.*

![Exemplo de inventário após o primeiro boot](assets/saida-lab01.png)

*Figura: Exemplo de inventário após o primeiro boot. A saída é ilustrativa; valide os valores no seu equipamento.*

**Objetivo:** instalar uma imagem Linux compatível com a placa e validar a inicialização.

**Pré-requisitos:** computador com leitor microSD, cartão de 64 GB, fonte adequada, cabo Ethernet e, idealmente, HDMI/teclado para o primeiro boot.

**Procedimento:**

1. Consulte https://armbian.com/boards/orangepi4pro e confirme que o modelo exibido é Orange Pi 4 Pro.
2. Escolha uma imagem Server/Minimal disponível para a placa. Leia as notas de versão, data de build, kernel e eventuais instruções especiais.
3. Baixe a imagem e a soma SHA, quando disponível. Verifique a integridade conforme as instruções publicadas.
4. Grave a imagem com Armbian Imager ou Balena Etcher. Confirme duas vezes o dispositivo de destino: a gravação apaga o cartão.
5. Insira o microSD, conecte Ethernet e alimentação. Use HDMI/teclado se necessário.
6. Complete o assistente inicial, defina senha forte e crie/valide usuário administrativo.
7. Aguarde o primeiro boot e registre a versão instalada.

**Comandos de inventário:**

```bash
cat /etc/os-release
uname -a
uname -m
hostnamectl
uptime
free -h
lsblk -f
df -hT
ip -br addr
```

**Prática:**
- Identifique distribuição, versão, kernel e arquitetura.
- Confirme `aarch64` ou `arm64` quando aplicável.
- Identifique o dispositivo e partição do microSD.
- Registre IP, hostname, memória disponível e espaço livre.

**Troubleshooting:**
- Sem vídeo: valide cabo/monitor e consulte LEDs e documentação da placa.
- Sem boot: confirme imagem exata da placa, gravação, integridade do arquivo, fonte e cartão.
- Sem rede: teste outro cabo/porta do roteador e examine `ip link` e `ip addr`.

**Aceite:** o sistema inicia, o usuário consegue autenticar e os comandos de inventário retornam dados coerentes.

---

## LAB-02 — Atualização e preparação do sistema

**Objetivo:** atualizar o sistema e instalar ferramentas de administração.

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

**Prática:**
- Diferencie `apt update`, `apt upgrade` e `apt full-upgrade`.
- Identifique quantos pacotes podem ser atualizados.
- Registre espaço em disco antes e depois.
- Consulte `man apt` e `apt --help`.

**Troubleshooting:** se houver erro de repositório, verifique conectividade, DNS, data/hora e arquivos em `/etc/apt/sources.list*`. Não misture repositórios de releases diferentes.

**Aceite:** sistema atualizado sem serviços essenciais em estado de falha.

---

## LAB-03 — Terminal, ajuda e navegação no filesystem


![Hierarquia básica do filesystem Linux](assets/hierarquia-linux.png)

*Figura: Hierarquia básica do filesystem Linux. A saída é ilustrativa; valide os valores no seu equipamento.*

**Objetivo:** navegar pela hierarquia Linux e obter ajuda sem depender de interface gráfica.

```bash
pwd
ls
ls -lah
cd /etc
pwd
cd -
cd ~
man ls
ls --help
```

**Conceitos:** caminho absoluto e relativo, diretório atual, arquivos ocultos, curingas (`*`, `?`), man pages e help.

**Prática:**
1. Crie `~/homelab/lab03`.
2. Liste arquivos ocultos de sua home.
3. Navegue para `/var/log` usando caminho absoluto.
4. Volte ao diretório anterior com `cd -`.
5. Localize a documentação de `chmod`.

```bash
mkdir -p ~/homelab/lab03
cd ~/homelab/lab03
pwd
```

**Desafio:** explique a diferença entre `.` , `..`, `~` e `/`.

**Aceite:** conseguir navegar sem se perder e localizar ajuda de comandos.

---

## LAB-04 — Arquivos, diretórios e filtros

**Objetivo:** criar, copiar, mover, visualizar, pesquisar e organizar dados.

```bash
mkdir -p ~/homelab/lab04/{entrada,saida,backup}
touch ~/homelab/lab04/entrada/inventario.txt
echo "servidor=opi-homelab" > ~/homelab/lab04/entrada/inventario.txt
cat ~/homelab/lab04/entrada/inventario.txt
cp ~/homelab/lab04/entrada/inventario.txt ~/homelab/lab04/backup/
mv ~/homelab/lab04/entrada/inventario.txt ~/homelab/lab04/saida/
find ~/homelab/lab04 -type f
grep -R "servidor" ~/homelab/lab04
```

**Prática:**
- Criar três arquivos e dois diretórios.
- Copiar um arquivo preservando o original.
- Mover um arquivo e confirmar a mudança.
- Encontrar arquivos por nome com `find`.
- Pesquisar texto com `grep`.

**Desafio:** listar arquivos `.log` em `/var/log` sem alterar nenhum arquivo.

**Aceite:** executar operações e explicar a diferença entre cópia e movimentação.

---

## LAB-05 — Redirecionamento, pipes e processamento de texto

**Objetivo:** combinar comandos para produzir relatórios.

```bash
printf "zeta\nalpha\nbeta\nalpha\n" > ~/homelab/lab05.txt
sort ~/homelab/lab05.txt
sort ~/homelab/lab05.txt | uniq
sort ~/homelab/lab05.txt | uniq -c
wc -l ~/homelab/lab05.txt
grep -n "alpha" ~/homelab/lab05.txt
sort ~/homelab/lab05.txt >> ~/homelab/relatorio.txt
```

**Conceitos:** `stdin`, `stdout`, `stderr`, `>`, `>>`, `2>`, `|`, `tee`, `sort`, `uniq`, `wc`, `head`, `tail`, `cut`.

**Prática:**
1. Criar arquivo com 10 linhas.
2. Contar linhas.
3. Ordenar conteúdo.
4. Contar ocorrências únicas.
5. Salvar saída em novo arquivo sem sobrescrever conteúdo anterior.
6. Redirecionar erros para arquivo separado.

**Desafio:** gerar um relatório com a quantidade de linhas e as cinco primeiras linhas de um arquivo.

**Aceite:** explicar a diferença entre `>` e `>>`, e entre pipeline e redirecionamento.

---

## LAB-06 — Usuários e grupos

**Objetivo:** administrar identidades locais e aplicar privilégio mínimo.

```bash
id
whoami
groups
getent passwd
getent group
sudo groupadd labops
sudo useradd -m -s /bin/bash aluno01
sudo passwd aluno01
sudo usermod -aG labops aluno01
id aluno01
```

**Prática:**
- Criar grupo `labops`.
- Criar usuário `aluno01`.
- Adicionar o usuário ao grupo.
- Consultar UID, GID e grupos suplementares.
- Testar login com `su - aluno01` e retornar com `exit`.

**Atenção:** não altere diretamente `/etc/passwd`, `/etc/shadow` ou `/etc/group` com editor. Use as ferramentas administrativas.

**Desafio:** explicar por que `usermod -aG` é diferente de `usermod -G`.

**Aceite:** usuário e grupo criados, associação confirmada e autenticação funcional.

---

## LAB-07 — Permissões, propriedade e umask


![Modelo visual de permissões Linux](assets/permissoes-linux.png)

*Figura: Modelo visual de permissões Linux. A saída é ilustrativa; valide os valores no seu equipamento.*

**Objetivo:** controlar acesso a arquivos e diretórios.

```bash
mkdir -p ~/homelab/lab07
touch ~/homelab/lab07/segredo.txt
ls -l ~/homelab/lab07
chmod 640 ~/homelab/lab07/segredo.txt
chmod 750 ~/homelab/lab07
stat ~/homelab/lab07/segredo.txt
umask
```

**Conceitos:** usuário, grupo, outros; `rwx`; permissões octais; `chmod`; `chown`; `chgrp`; `umask`; permissões em diretórios.

**Prática:**
- Criar arquivo acessível para proprietário e grupo, sem acesso para outros.
- Criar diretório com acesso restrito.
- Testar acesso como outro usuário.
- Usar `chmod -R` somente em diretório de laboratório.

**Desafio:** definir permissões para que o proprietário tenha `rwx`, o grupo `r-x` e outros nenhum acesso.

**Aceite:** explicar o efeito de cada dígito e validar com `stat` e testes de acesso.

---

## LAB-08 — Pacotes e repositórios

**Objetivo:** instalar, consultar e remover software com segurança.

```bash
apt search nginx
apt show nginx
sudo apt install nginx
dpkg -l nginx
apt policy nginx
sudo apt remove nginx
```

**Prática:**
- Pesquisar um pacote.
- Consultar versão, origem e dependências.
- Instalar um pacote pequeno.
- Identificar arquivos instalados com `dpkg -L`.
- Remover o pacote e verificar o estado.

**Desafio:** diferenciar `remove` de `purge` e explicar por que não se deve adicionar repositórios aleatórios.

**Aceite:** instalar e remover um pacote sem quebrar dependências do sistema.

---

## LAB-09 — Processos e recursos

**Objetivo:** identificar consumo de CPU/memória e controlar processos.

```bash
ps aux
top
htop
pgrep sshd
free -h
uptime
```

**Prática:**
- Identificar processos que mais consomem memória.
- Consultar PID de um processo.
- Iniciar um processo em segundo plano (`sleep 300 &`).
- Localizá-lo e encerrá-lo com `kill`.
- Diferenciar `kill`, `pkill` e `killall`.

**Desafio:** diagnosticar um processo que consome CPU sem encerrar processos essenciais.

**Aceite:** localizar, interpretar e encerrar apenas o processo de teste.

---

## LAB-10 — Logs, systemd e rotina de diagnóstico

**Objetivo:** consultar logs e entender unidades systemd.

```bash
systemctl status
systemctl --failed
systemctl list-units --type=service
journalctl -b
journalctl -p warning
journalctl -u ssh --since today
```

**Prática:**
- Consultar serviços ativos.
- Identificar falhas.
- Examinar logs do boot atual.
- Consultar logs do SSH.
- Registrar diferença entre `start`, `stop`, `restart`, `reload`, `enable` e `disable`.

**Desafio:** encontrar mensagens de erro de um serviço e escrever uma hipótese de causa.

**Aceite do nível inicial:** executar tarefas básicas de administração, explicar permissões e usuários, consultar logs e produzir inventário do sistema.

---

# TRILHA 2 — NÍVEL INTERMEDIÁRIO
## Administração de sistemas, redes, serviços e segurança
**Laboratórios 11 a 20 | Carga sugerida: 30–40 horas**

### Competências ao final do nível

- Diagnosticar rede e resolução de nomes.
- Administrar SSH com segurança.
- Entender discos, filesystems e montagem.
- Criar e administrar serviços systemd.
- Implantar serviços de rede e aplicações.
- Configurar firewall e controles de acesso.
- Executar backup e restauração.

---

## LAB-11 — Inventário de hardware e kernel

**Objetivo:** produzir inventário técnico do servidor.

```bash
lscpu
lsmem
free -h
lsblk -o NAME,SIZE,FSTYPE,MOUNTPOINTS,MODEL
lspci
lsusb
uname -a
cat /proc/cpuinfo
cat /proc/meminfo
```

**Prática:** criar relatório com CPU, RAM, kernel, arquitetura, dispositivos USB, armazenamento e interfaces de rede.

**Desafio:** identificar quais dados vêm de `/proc`, `/sys` e ferramentas de userspace.

**Aceite:** relatório salvo em `~/homelab/relatorios/inventario.txt`.

---

## LAB-12 — Armazenamento, filesystem e montagem

**Objetivo:** entender partições, sistemas de arquivos e pontos de montagem.

```bash
lsblk -f
blkid
df -hT
du -sh ~/homelab
findmnt
mount
```

**Prática segura:**
- Identificar partições e filesystem do microSD.
- Consultar UUID.
- Criar uma imagem de arquivo de teste com `truncate` e estudar seu tamanho lógico.
- Examinar `/etc/fstab` sem modificá-lo inicialmente.
- Montar um dispositivo USB de dados somente depois de identificar corretamente o dispositivo.

**Atenção:** nunca execute `mkfs`, `dd` ou formatação em dispositivo sem confirmar modelo, tamanho e destino. Não pratique partição no cartão que contém o sistema.

**Desafio:** explicar diferença entre `df` e `du`.

**Aceite:** mapear filesystem, partição, UUID e ponto de montagem.

---

## LAB-13 — Agendamento com cron e timers

**Objetivo:** automatizar tarefas recorrentes.

```bash
crontab -l
crontab -e
```

Exemplo de tarefa de laboratório para registrar data e uso de disco:

```bash
mkdir -p ~/homelab/logs
(crontab -l 2>/dev/null; echo '*/15 * * * * date >> $HOME/homelab/logs/agenda.log') | crontab -
```

**Prática:**
- Agendar registro de data a cada 15 minutos.
- Verificar execução.
- Remover a tarefa ao concluir.
- Consultar logs do cron, conforme a distribuição.

**Desafio:** comparar cron com systemd timers.

**Aceite:** tarefa executada, registrada e removida corretamente.

---

## LAB-14 — Fundamentos de redes Linux


![Exemplo de saída de diagnóstico de rede](assets/saida-lab14.png)

*Figura: Exemplo de saída de diagnóstico de rede. A saída é ilustrativa; valide os valores no seu equipamento.*

**Objetivo:** interpretar interfaces, endereços, rotas e portas.

```bash
ip -br link
ip -br addr
ip route
ip neigh
ss -tulpen
ping -c 4 1.1.1.1
```

**Prática:**
- Identificar interface Ethernet.
- Registrar IPv4, prefixo e gateway.
- Consultar tabela de rotas.
- Identificar portas em escuta.
- Diferenciar conectividade IP de resolução DNS.

**Desafio:** desenhar o caminho entre notebook, Orange Pi, roteador e internet.

**Aceite:** relatório de rede com interface, IP, gateway e portas em escuta.

---

## LAB-15 — DNS e diagnóstico de conectividade

**Objetivo:** diagnosticar resolução de nomes e conectividade.

```bash
getent hosts debian.org
dig debian.org
resolvectl status
ip route
traceroute debian.org
curl -I https://debian.org
```

Alguns comandos podem depender do resolvedor instalado. Use `cat /etc/resolv.conf` para examinar a configuração efetiva.

**Prática:**
- Resolver um domínio.
- Consultar registros A/AAAA.
- Testar conectividade IP.
- Testar HTTPS.
- Comparar falha de DNS com falha de rota.

**Desafio:** diagnosticar um cenário em que `ping 1.1.1.1` funciona, mas nomes não resolvem.

**Aceite:** registrar evidências e identificar a camada provável da falha.

---

## LAB-16 — SSH e administração remota segura

**Objetivo:** administrar o Orange Pi remotamente.

```bash
sudo systemctl status ssh
sudo ss -tlnp | grep ':22'
```

No computador cliente:

```bash
ssh-keygen -t ed25519
ssh-copy-id usuario@IP_DO_ORANGE_PI
ssh usuario@IP_DO_ORANGE_PI
```

Antes de desabilitar autenticação por senha:
1. confirme que a chave funciona em uma segunda sessão;
2. mantenha uma sessão administrativa aberta;
3. tenha console local disponível;
4. faça backup do arquivo de configuração.

**Prática:**
- Criar chave Ed25519.
- Instalar chave pública.
- Validar autenticação.
- Examinar `/etc/ssh/sshd_config` e diretórios `sshd_config.d`.
- Ajustar configuração somente após validar sintaxe com `sshd -t`.

**Desafio:** documentar um procedimento de recuperação caso a chave seja perdida.

**Aceite:** acesso remoto por chave validado sem perder acesso administrativo.

---

## LAB-17 — Firewall e hardening básico

**Objetivo:** reduzir a superfície de ataque.

Se UFW estiver disponível:

```bash
sudo ufw status verbose
sudo ufw allow OpenSSH
sudo ufw enable
sudo ufw status numbered
```

**Prática:**
- Identificar portas abertas.
- Permitir somente SSH na LAN.
- Testar conexão de outro equipamento.
- Criar regra para serviço de laboratório e removê-la ao terminar.
- Consultar atualizações de segurança.

**Atenção:** não habilite firewall remotamente antes de permitir a porta SSH e confirmar o acesso por outra sessão. Regras variam conforme interface e política de rede.

**Desafio:** documentar política de entrada padrão e portas autorizadas.

**Aceite:** regras documentadas e acesso remoto preservado.

---

## LAB-18 — systemd: criação de serviço próprio

**Objetivo:** executar uma aplicação de teste como serviço gerenciado.

Crie um script:

```bash
mkdir -p ~/homelab/lab18
nano ~/homelab/lab18/heartbeat.sh
```

Conteúdo:

```bash
#!/usr/bin/env bash
while true; do
  echo "$(date -Is) homelab ativo"
  sleep 60
done
```

Torne executável:

```bash
chmod 750 ~/homelab/lab18/heartbeat.sh
```

Crie uma unidade de usuário ou, como exercício administrativo, uma unidade de sistema com usuário dedicado e caminhos apropriados. Não execute serviço permanente como root sem necessidade.

**Prática:**
- Criar serviço de teste.
- Iniciar, parar e habilitar.
- Consultar `systemctl status` e `journalctl -u`.
- Simular falha e interpretar o log.

**Desafio:** definir `Restart=on-failure` e justificar o comportamento.

**Aceite:** serviço inicia, registra logs e pode ser controlado pelo systemd.

---

## LAB-19 — Servidor Web Nginx


![Exemplo de validação do serviço Nginx](assets/saida-lab19.png)

*Figura: Exemplo de validação do serviço Nginx. A saída é ilustrativa; valide os valores no seu equipamento.*

**Objetivo:** publicar uma página web na rede local.

```bash
sudo apt update
sudo apt install nginx
sudo systemctl enable --now nginx
systemctl status nginx
curl -I http://127.0.0.1
```

Crie uma página de laboratório em diretório apropriado e configure um *server block* próprio. Faça backup da configuração antes de alterar.

```bash
sudo nginx -t
sudo systemctl reload nginx
```

**Prática:**
- Confirmar serviço ativo.
- Publicar página HTML simples.
- Acessar pelo IP do Orange Pi a partir de outro equipamento.
- Examinar logs de acesso e erro.

**Desafio:** diagnosticar erro HTTP 403 e erro HTTP 502 em cenários controlados.

**Aceite:** página acessível na LAN e configuração validada.

---

## LAB-20 — Compartilhamento de arquivos e backup

**Objetivo:** compartilhar dados e criar rotina de cópia.

Escolha um protocolo para estudar primeiro:
- NFS: compartilhamento entre sistemas Unix/Linux.
- Samba: compartilhamento compatível com clientes Windows.

**Prática:**
- Criar diretório exclusivo para dados de laboratório.
- Definir grupo e permissões.
- Instalar e configurar NFS ou Samba.
- Restringir acesso à rede local.
- Testar leitura e escrita com usuário autorizado.
- Criar backup com `rsync`.

Exemplo de cópia local:

```bash
rsync -avh --dry-run ~/homelab/ /caminho/do/backup/homelab/
```

Depois de validar origem e destino, remova `--dry-run`.

**Desafio:** simular exclusão acidental de arquivo e restaurar a cópia.

**Aceite do nível intermediário:** administrar rede, SSH, firewall, serviços e compartilhamento, demonstrando diagnóstico e recuperação.

---

# TRILHA 3 — NÍVEL AVANÇADO
## Automação, containers, observabilidade e operação
**Laboratórios 21 a 30 | Carga sugerida: 35–50 horas**

### Competências ao final do nível

- Criar scripts Bash robustos.
- Automatizar configuração com Ansible.
- Construir serviços em containers ARM64.
- Implantar observabilidade leve.
- Padronizar backup e recuperação.
- Aplicar hardening e gestão de mudanças.
- Construir um projeto final documentado.

---

## LAB-21 — Bash: variáveis, condições e loops

**Objetivo:** desenvolver scripts administrativos.

```bash
#!/usr/bin/env bash
set -euo pipefail

HOST="$(hostname)"
DATA="$(date -Is)"
echo "Host: ${HOST}"
echo "Data: ${DATA}"
```

**Prática:**
- Criar script de inventário.
- Usar variáveis e argumentos.
- Implementar `if`, `case`, `for` e `while`.
- Validar argumentos.
- Tratar erros e códigos de saída.

**Desafio:** script que recebe um caminho e informa se existe, se é arquivo ou diretório e quanto ocupa.

**Aceite:** script executável, validado com entradas corretas e incorretas.

---

## LAB-22 — Bash: logs, relatórios e tratamento de erros

**Objetivo:** criar automação com rastreabilidade.

**Prática:**
- Criar função de logging.
- Registrar timestamp e nível de severidade.
- Tratar falhas com `trap`.
- Validar dependências antes de executar.
- Gerar relatório de CPU, RAM, disco e serviços com falha.

**Desafio:** criar script de health check que retorne código diferente de zero quando um critério crítico falhar.

**Aceite:** saída legível, log persistente e código de retorno coerente.

---

## LAB-23 — Agendamento e automação operacional

**Objetivo:** automatizar inventário, limpeza controlada e backup.

**Prática:**
- Agendar health check.
- Criar política de retenção de logs.
- Automatizar backup com `rsync`.
- Registrar início, fim e resultado.
- Evitar sobreposição de execuções com `flock`.

**Desafio:** simular destino de backup indisponível e garantir que o script reporte falha.

**Aceite:** rotina agendada, logs disponíveis e falhas detectáveis.

---

## LAB-24 — Ansible para administração de configuração

**Objetivo:** introduzir *Infrastructure as Code* para Linux.

O Orange Pi pode atuar como nó gerenciado. O controlador Ansible pode ser seu notebook/desktop, evitando consumo desnecessário de RAM no SBC.

No controlador, instale Ansible conforme a distribuição. Crie inventário:

```ini
[homelab]
opi-homelab ansible_host=192.168.1.150 ansible_user=SEU_USUARIO
```

Teste:

```bash
ansible homelab -i inventory.ini -m ping
```

**Prática:**
- Criar inventário.
- Configurar conexão SSH.
- Executar módulos `ping`, `setup` e `apt`.
- Criar playbook para instalar ferramentas.
- Tornar execução idempotente.

**Desafio:** reconstruir a preparação básica do servidor por playbook.

**Aceite:** playbook executado sem erro e repetido sem alterações desnecessárias.

---

## LAB-25 — Containers: fundamentos e instalação do Docker


![Conceitos de containers e Docker](assets/docker-conceitos.png)

*Figura: Conceitos de containers e Docker. A saída é ilustrativa; valide os valores no seu equipamento.*

![Exemplo de validação do Docker](assets/saida-lab25.png)

*Figura: Exemplo de validação do Docker. A saída é ilustrativa; valide os valores no seu equipamento.*

**Objetivo:** compreender imagens, containers, volumes e redes.

Antes de instalar, confirme suporte da distribuição e arquitetura:

```bash
uname -m
cat /etc/os-release
```

Use a documentação oficial do Docker para Debian/Ubuntu e confirme que a versão e o repositório são compatíveis com a imagem da placa. Não misture instruções de distribuições diferentes.

**Prática:**
- Instalar Docker Engine pelo método oficial compatível.
- Executar container de teste.
- Consultar `docker ps`, `docker images` e `docker logs`.
- Publicar uma porta local.
- Remover container e imagem de teste.

**Atenção:** pertencer ao grupo `docker` equivale, na prática, a privilégio elevado sobre o host. Não adicione usuários sem entender essa implicação.

**Desafio:** explicar diferença entre imagem, container e volume.

**Aceite:** container ARM64 executado e removido corretamente.

---

## LAB-26 — Docker Compose, volumes e redes

**Objetivo:** implantar aplicação com configuração declarativa.

**Prática:**
- Criar projeto com `compose.yaml`.
- Subir Nginx em container.
- Persistir conteúdo com volume.
- Criar rede própria.
- Examinar logs e estado.
- Atualizar e recriar container.

Comandos de referência:

```bash
docker compose config
docker compose up -d
docker compose ps
docker compose logs
docker compose down
```

**Desafio:** reiniciar o container e comprovar que o conteúdo persistente permanece.

**Aceite:** aplicação gerenciada por Compose e dados persistentes.

---

## LAB-27 — Monitoramento e observabilidade

**Objetivo:** observar saúde e comportamento do servidor.

Comece por ferramentas locais:

```bash
uptime
free -h
df -h
vmstat 1 5
iostat
ss -s
systemctl --failed
```

Instale ferramentas adicionais somente quando necessário. Netdata pode ser estudado como opção, mas avalie consumo de RAM, armazenamento e exposição da interface web.

**Prática:**
- Registrar baseline de CPU, RAM, disco e rede.
- Acompanhar processo sob carga controlada.
- Identificar tendência de crescimento de disco.
- Monitorar disponibilidade de um serviço.
- Criar painel local protegido.

**Desafio:** identificar se uma lentidão está relacionada a CPU, memória, I/O ou rede.

**Aceite:** relatório com métricas, baseline e interpretação.

---

## LAB-28 — Backup, restauração e recuperação

**Objetivo:** provar que os dados podem ser recuperados.

**Prática:**
- Definir o que será protegido.
- Separar dados, configurações e segredos.
- Criar backup para dispositivo externo ou outro host.
- Gerar checksum.
- Restaurar em diretório alternativo.
- Comparar conteúdo e permissões.
- Documentar RPO e RTO pretendidos.

Ferramentas possíveis: `rsync`, `tar`, `sha256sum`.

**Desafio:** recuperar uma configuração de serviço a partir do backup sem sobrescrever a versão atual.

**Aceite:** restauração comprovada, não apenas backup criado.

---

## LAB-29 — Hardening e operação segura

**Objetivo:** aplicar controles de segurança e gestão operacional.

**Prática:**
- Revisar usuários e grupos.
- Revisar sudoers com `visudo`.
- Validar SSH por chave.
- Revisar portas e regras de firewall.
- Aplicar atualizações.
- Remover serviços desnecessários.
- Proteger arquivos de configuração e segredos.
- Revisar logs de autenticação.
- Documentar mudanças e plano de rollback.

**Desafio:** executar uma revisão de segurança e produzir uma lista de riscos, evidências e ações corretivas.

**Aceite:** checklist de hardening preenchido, sem perda de acesso administrativo.

---

## LAB-30 — Projeto integrador: servidor de infraestrutura Linux

**Objetivo:** consolidar o treinamento em uma implantação documentada.

### Arquitetura proposta

- Orange Pi 4 Pro como servidor Linux ARM64.
- SSH para administração remota.
- Nginx para aplicação web interna.
- Serviço de compartilhamento de arquivos.
- Docker Compose para uma aplicação leve.
- Scripts Bash para inventário e health check.
- Ansible executado pelo computador controlador.
- Backup externo e procedimento de restauração.
- Monitoramento de recursos e serviços.

### Entregáveis

1. Diagrama lógico da arquitetura.
2. Inventário de hardware e software.
3. Endereçamento e regras de rede.
4. Configurações dos serviços.
5. Scripts e playbooks versionados.
6. Arquivo Compose.
7. Plano de backup e evidência de restauração.
8. Checklist de hardening.
9. Relatório de testes.
10. Procedimento operacional e troubleshooting.

### Cenários obrigatórios de teste

- Reiniciar o servidor e validar os serviços.
- Interromper o Nginx e diagnosticar.
- Simular falta de espaço em diretório de teste.
- Remover um container e recriá-lo.
- Restaurar arquivo excluído.
- Validar acesso remoto e firewall.
- Identificar consumo anormal de memória.
- Executar novamente o playbook Ansible.

**Aceite final:** o servidor deve ser administrável, documentado, recuperável e capaz de executar os serviços previstos sem exceder os recursos disponíveis.

---

# Avaliação e progressão

| Etapa | Evidência para avançar |
|---|---|
| Inicial | 10 laboratórios concluídos e comandos fundamentais dominados |
| Intermediário | Serviços, rede, SSH, firewall e backup validados |
| Avançado | Automação, containers, monitoramento e recuperação demonstrados |
| Projeto final | Documentação, testes e operação ponta a ponta |

Sugestão de avaliação por laboratório:
- 30% execução correta;
- 25% compreensão dos conceitos;
- 25% troubleshooting;
- 20% documentação e evidências.

A conclusão deve ser baseada em evidências, não apenas na execução dos comandos.

---

# Estrutura recomendada do repositório Git

```text
homelab-linux-orange-pi/
├── README.md
├── docs/
│   ├── arquitetura.md
│   ├── inventario.md
│   ├── rede.md
│   └── operacao.md
├── inicial/
│   ├── lab-01-instalacao/
│   ├── lab-02-atualizacao/
│   ├── lab-03-terminal/
│   └── ...
├── intermediario/
│   ├── lab-11-inventario/
│   ├── lab-12-storage/
│   └── ...
├── avancado/
│   ├── lab-21-bash/
│   ├── lab-24-ansible/
│   ├── lab-25-docker/
│   └── ...
├── scripts/
├── ansible/
├── containers/
├── evidencias/
└── troubleshooting/
```

Não armazene senhas, chaves privadas, tokens ou arquivos `.env` com segredos no Git.

---

# Referências técnicas

Consulte a documentação oficial sempre que possível:

1. Armbian – página específica do Orange Pi 4 Pro: https://armbian.com/boards/orangepi4pro
2. Armbian – documentação: https://docs.armbian.com/
3. Manual oficial Orange Pi 4 Pro: https://orangepi.net/wp-content/uploads/2026/01/OrangePi_4_Pro_A733_User-Manual_v1.4.pdf
4. Linux man-pages: https://man7.org/linux/man-pages/
5. Debian Administrator's Handbook: https://debian-handbook.info/
6. Ubuntu Server documentation: https://documentation.ubuntu.com/server/
7. Docker documentation: https://docs.docker.com/
8. Ansible documentation: https://docs.ansible.com/
9. Nginx documentation: https://nginx.org/en/docs/

---

# Controle de progresso geral

| Nível | Laboratórios | Situação |
|---|---:|---|
| Inicial | 01–10 | Não iniciado |
| Intermediário | 11–20 | Bloqueado pelo nível inicial |
| Avançado | 21–30 | Bloqueado pelo nível intermediário |
| Projeto integrador | 30 | Pendente |

**Regra de ouro:** faça uma mudança por vez, registre o estado anterior, valide o resultado e mantenha um caminho de recuperação. Esse método é tão importante quanto conhecer os comandos Linux.

# Edição 2.0 — Guia visual, respostas de referência e GitHub

## Como interpretar as imagens e respostas esperadas

As imagens de terminal desta apostila são **saídas ilustrativas**, não capturas do Orange Pi do aluno. Elas demonstram formato e critérios de sucesso. O endereço IP, hostname, versão do kernel, quantidade de memória disponível, nomes de interfaces, UID/GID, versão de pacotes e identificadores de containers variam.

Ao validar um exercício, procure a condição técnica indicada, não a igualdade literal de todos os caracteres.

## Mapa visual da infraestrutura

![Arquitetura lógica do homelab](assets/arquitetura-homelab.png)

O notebook é o cliente administrativo; o roteador fornece conectividade; o Orange Pi executa o Linux e os serviços. Comece com serviços acessíveis apenas na rede local.

## Ilustração: hierarquia do Linux

![Hierarquia simplificada do filesystem](assets/hierarquia-linux.png)

| Caminho | Finalidade |
|---|---|
| `/etc` | Configurações do sistema |
| `/var` | Dados variáveis, filas, cache e logs |
| `/var/log` | Logs |
| `/home` | Diretórios pessoais |
| `/usr` | Programas, bibliotecas e documentação |
| `/tmp` | Arquivos temporários |

## Ilustração: permissões

![Modelo de permissões](assets/permissoes-linux.png)

Exemplo: `chmod 750 diretorio` concede leitura, escrita e travessia ao proprietário; leitura e travessia ao grupo; nenhum acesso aos demais. Em diretórios, `x` significa poder atravessar/acessar o diretório.

## Respostas esperadas e validação dos 30 laboratórios

As referências abaixo complementam os critérios de aceite descritos em cada laboratório.

| Laboratório | Resposta/resultado esperado | Como validar |
|---|---|---|
| 01 | Sistema inicializa; arquitetura ARM64 (`aarch64` em muitas imagens); hostname e armazenamento identificados | `cat /etc/os-release`, `uname -m`, `lsblk -f` |
| 02 | Índice de pacotes atualizado; atualizações aplicadas; sem falhas críticas | `apt list --upgradable`, `systemctl --failed` |
| 03 | Caminho atual e navegação coerentes; ajuda de comando localizada | `pwd`, `man chmod` |
| 04 | Arquivos copiados/movidos e encontrados no destino esperado | `find ~/homelab/lab04 -type f` |
| 05 | `>` sobrescreve; `>>` acrescenta; pipe envia saída ao próximo comando | `wc -l`, `sort`, `uniq -c`, `cat relatorio.txt` |
| 06 | Usuário e grupo existem; usuário consta em `labops` | `id aluno01`, `getent group labops` |
| 07 | Modo 750 resulta em `rwxr-x---`; arquivo 640 em `rw-r-----` | `stat -c '%A %a %n' caminho` |
| 08 | Pacote instalado e versão/origem identificadas | `dpkg -l pacote`, `apt policy pacote` |
| 09 | Processo de teste aparece com PID e é encerrado sem afetar serviços essenciais | `pgrep -a sleep`, `ps`, `kill PID` |
| 10 | Serviços e logs consultáveis; falhas identificadas | `systemctl --failed`, `journalctl -b` |
| 11 | Inventário contém CPU, RAM, kernel, discos e interfaces | conferir relatório salvo |
| 12 | Partições, filesystem, UUID e pontos de montagem mapeados | `lsblk -f`, `findmnt`, `df -hT` |
| 13 | Tarefa agendada executa e grava log; remoção confirmada | `crontab -l`, conferir arquivo de log |
| 14 | Interface, endereço, gateway e portas em escuta identificados | `ip -br addr`, `ip route`, `ss -tulpen` |
| 15 | DNS e conectividade testados separadamente; hipótese de falha justificada | `dig`, `getent hosts`, `curl -I` |
| 16 | Login SSH por chave funciona em nova sessão | `ssh -v usuario@host` e logs do SSH |
| 17 | Firewall ativo com regra SSH permitida; acesso remoto preservado | `sudo ufw status verbose` |
| 18 | Serviço de teste gerenciado pelo systemd e logs acessíveis | `systemctl status nome`, `journalctl -u nome` |
| 19 | Nginx ativo e HTTP retorna 200 na página de teste | `systemctl is-active nginx`, `curl -I` |
| 20 | Compartilhamento acessível apenas aos usuários/rede autorizados; restauração testada | teste de cliente e comparação de checksum |
| 21 | Script aceita argumentos e identifica tipo de caminho | executar com caminho válido e inválido |
| 22 | Health check registra logs e retorna código de saída coerente | `echo $?`, examinar log |
| 23 | Rotina agendada executa, registra sucesso/falha e evita concorrência | log, `flock`, cron/timer |
| 24 | Ansible alcança host e playbook é idempotente | `ansible ... -m ping`, segunda execução |
| 25 | Container ARM64 executa, logs e estado são consultáveis | `docker ps`, `docker logs` |
| 26 | Compose sobe serviço e dados sobrevivem à recriação do container | `docker compose ps`, validar volume |
| 27 | Baseline de CPU, RAM, disco e rede documentado | métricas e relatório comparativo |
| 28 | Backup restaurado em destino alternativo e checksum confere | `sha256sum` antes/depois |
| 29 | Hardening documentado; acesso administrativo continua funcionando | checklist e testes de acesso |
| 30 | Serviços, automação, backup, segurança e documentação validados ponta a ponta | relatório de aceite e evidências |

### Saídas de terminal ilustrativas

**LAB-01 — Arquitetura e memória**

![Saída ilustrativa LAB-01](assets/saida-lab01.png)

O resultado de `uname -m` deve indicar a arquitetura da imagem. Em uma instalação ARM64, normalmente será `aarch64`. A memória apresentada por `free -h` varia com kernel, serviços e cache.

**LAB-06 — Usuários e grupos**

![Saída ilustrativa LAB-06](assets/saida-lab06.png)

O UID/GID é atribuído pelo sistema e pode não ser 1001/1002. O critério é que `id aluno01` mostre o grupo suplementar `labops`.

**LAB-14 — Rede**

![Saída ilustrativa LAB-14](assets/saida-lab14.png)

O IP `192.168.1.150` é fictício. Use o IP efetivamente atribuído pelo seu roteador.

**LAB-19 — Nginx**

![Saída ilustrativa LAB-19](assets/saida-lab19.png)

O critério é o serviço ativo e uma resposta HTTP bem-sucedida. A versão e os cabeçalhos podem variar.

**LAB-25 — Docker**

![Saída ilustrativa LAB-25](assets/saida-lab25.png)

O ID do container e o tempo de execução são variáveis. Confirme imagem, estado e mapeamento de portas.

---

# GitHub — Construção do portfólio passo a passo

## Objetivo

O repositório será o diário técnico do homelab. Ele deve permitir acompanhar o que foi estudado, reproduzir configurações, consultar soluções e demonstrar competências.

![Fluxo Git e GitHub](assets/fluxo-github.png)

## Etapa 1 — Criar a conta e o repositório

1. Acesse https://github.com/ e entre na sua conta.
2. Clique em **New repository**.
3. Nome sugerido: `homelab-linux-orange-pi`.
4. Descrição: `Laboratório prático de Linux, redes e infraestrutura com Orange Pi 4 Pro`.
5. Escolha **Public** se quiser construir um portfólio público; escolha **Private** se preferir manter o trabalho privado.
6. Marque a opção para adicionar um README.
7. Crie o repositório.

Não publique endereços IP públicos, dados pessoais, credenciais, chaves SSH privadas, tokens, arquivos `.env` com segredos ou configurações sensíveis da rede doméstica.

## Etapa 2 — Preparar Git no computador de administração

Instale Git no notebook/desktop, não necessariamente no Orange Pi. Configure sua identidade:

```bash
git --version
git config --global user.name "Seu Nome"
git config --global user.email "seu-email@example.com"
git config --global init.defaultBranch main
```

Use o e-mail configurado na sua conta GitHub ou o endereço privado `noreply` disponibilizado nas configurações do GitHub.

## Etapa 3 — Clonar o repositório

Copie a URL HTTPS ou SSH do repositório:

```bash
git clone https://github.com/SEU_USUARIO/homelab-linux-orange-pi.git
cd homelab-linux-orange-pi
```

## Etapa 4 — Criar a estrutura de diretórios

```bash
mkdir -p docs/arquitetura docs/referencias
mkdir -p labs/inicial labs/intermediario labs/avancado
mkdir -p scripts/bash scripts/backup scripts/monitoramento
mkdir -p ansible/inventory ansible/playbooks ansible/roles
mkdir -p containers/nginx containers/compose
mkdir -p evidencias/inicial evidencias/intermediario evidencias/avancado
mkdir -p troubleshooting
```

Estrutura recomendada:

```text
homelab-linux-orange-pi/
├── README.md
├── LICENSE
├── .gitignore
├── docs/
│   ├── arquitetura/
│   ├── referencias/
│   ├── rede.md
│   ├── inventario.md
│   └── operacao.md
├── labs/
│   ├── inicial/
│   │   ├── lab-01-instalacao/
│   │   ├── lab-02-atualizacao/
│   │   └── ...
│   ├── intermediario/
│   └── avancado/
├── scripts/
│   ├── bash/
│   ├── backup/
│   └── monitoramento/
├── ansible/
│   ├── inventory/
│   ├── playbooks/
│   └── roles/
├── containers/
│   ├── nginx/
│   └── compose/
├── evidencias/
│   ├── inicial/
│   ├── intermediario/
│   └── avancado/
└── troubleshooting/
```

## Etapa 5 — Definir um padrão para cada laboratório

Cada pasta de laboratório deve conter, quando aplicável:

```text
lab-01-instalacao/
├── README.md
├── comandos.sh
├── saida-esperada.md
├── troubleshooting.md
└── evidencias/
```

Modelo de `README.md` para cada laboratório:

```markdown
# LAB-XX — Título

## Objetivo
O que será aprendido?

## Ambiente
- Equipamento:
- Distribuição:
- Kernel:
- Data:

## Pré-requisitos
- [ ] Pré-requisito 1
- [ ] Pré-requisito 2

## Conceitos
Explique os conceitos utilizados.

## Procedimento
1. Passo inicial.
2. Comando executado.
3. Validação.

## Resultado esperado
Descreva o que deve acontecer e quais campos validar.

## Resultado obtido
Registre o que aconteceu no seu ambiente.

## Troubleshooting
| Sintoma | Causa provável | Diagnóstico | Correção |
|---|---|---|---|

## Evidências
Links para capturas ou logs sanitizados.

## Aprendizados
O que ficou claro? O que precisa revisar?
```

## Etapa 6 — Criar o `.gitignore`

```gitignore
# Segredos e variáveis locais
.env
.env.*
!.env.example
*.pem
*.key
id_rsa
id_ed25519

# Dados e logs locais
*.log
*.sqlite
*.db
backup/
tmp/

# Arquivos de sistema/editor
.DS_Store
Thumbs.db
.vscode/
.idea/
```

Revise as exceções antes de usar. Não ignore arquivos de exemplo sem segredos que sejam necessários para reproduzir o laboratório.

## Etapa 7 — Fazer o primeiro commit

```bash
git status
git add README.md .gitignore docs labs scripts ansible containers
git commit -m "docs: estrutura inicial do homelab Linux"
git push origin main
```

O fluxo normal será:

```bash
git status
git add .
git commit -m "lab-01: documenta instalacao e validacao"
git push
```

Prefira `git add` com caminhos específicos quando houver arquivos temporários ou sensíveis no diretório.

## Etapa 8 — Trabalhar com branches

Para mudanças maiores, crie uma branch:

```bash
git switch -c lab/lab-02-atualizacao
```

Depois de testar:

```bash
git add labs/inicial/lab-02-atualizacao
git commit -m "lab-02: registra atualizacao do sistema"
git push -u origin lab/lab-02-atualizacao
```

Abra um Pull Request no GitHub, revise as alterações e faça o merge em `main`.

Para um projeto individual, não é necessário criar branch para cada pequeno ajuste. Use branches para mudanças isoladas que mereçam revisão.

## Etapa 9 — Usar Issues como plano de estudos

Crie uma Issue para cada laboratório, com:
- Objetivo.
- Pré-requisitos.
- Checklist de execução.
- Evidências necessárias.
- Problemas encontrados.
- Critério de conclusão.

Labels sugeridas:
- `nivel:inicial`
- `nivel:intermediario`
- `nivel:avancado`
- `tipo:documentacao`
- `tipo:script`
- `tipo:troubleshooting`
- `status:em-andamento`
- `status:concluido`

Use o Projects do GitHub como quadro de acompanhamento, se desejar.

## Etapa 10 — Construir o README principal

O README da raiz deve funcionar como página inicial do portfólio:

```markdown
# Homelab Linux — Orange Pi 4 Pro

Laboratório prático de Linux, redes e infraestrutura.

## Objetivos
- Administração Linux ARM64
- Redes e serviços
- Segurança e hardening
- Bash e Ansible
- Docker e observabilidade

## Hardware
- Orange Pi 4 Pro
- 4 GB RAM
- microSD 64 GB

## Trilhas
- [Inicial — Labs 01 a 10](labs/inicial/)
- [Intermediário — Labs 11 a 20](labs/intermediario/)
- [Avançado — Labs 21 a 30](labs/avancado/)

## Arquitetura
Consulte [documentação](docs/arquitetura/).

## Progresso
| Nível | Concluídos | Total |
|---|---:|---:|
| Inicial | 0 | 10 |
| Intermediário | 0 | 10 |
| Avançado | 0 | 10 |

## Segurança
Nenhuma credencial, chave privada ou segredo é armazenado neste repositório.
```

Atualize a tabela conforme concluir os laboratórios.

## Etapa 11 — Publicar evidências com segurança

Para cada laboratório, salve:
- Saída de comandos relevante, após remover dados sensíveis.
- Diagrama atualizado.
- Configuração sanitizada.
- Resultado de teste.
- Registro de troubleshooting.

Nunca publique:
- Senhas ou tokens.
- Chaves privadas.
- IP público e detalhes que exponham a rede doméstica.
- Logs com nomes, e-mails ou identificadores pessoais.
- Dumps de configuração com segredos.

## Etapa 12 — Rotina semanal de evolução

1. Escolha um laboratório.
2. Leia a teoria e os riscos.
3. Execute no Orange Pi.
4. Registre resultado real e evidências.
5. Documente um problema ou aprendizado.
6. Faça commit.
7. Atualize o progresso no README ou Project.
8. Revise o conteúdo antes de avançar.

---

# Sugestões para evoluir o portfólio

Após concluir os 30 laboratórios, mantenha projetos derivados:

1. **Linux Server Baseline:** inventário e configuração inicial reproduzível.
2. **Bash Operations Toolkit:** scripts de inventário, health check e backup.
3. **Ansible Homelab:** playbooks idempotentes para configuração do servidor.
4. **Docker Services:** serviços em Compose com volumes e redes.
5. **Monitoring & Recovery:** métricas, alertas locais e testes de restauração.
6. **Runbooks:** procedimentos operacionais para falhas comuns.

## Critério de qualidade do portfólio

Um laboratório bem documentado permite que outra pessoa:
- entenda o objetivo;
- identifique os pré-requisitos;
- reproduza os passos;
- compare o resultado;
- diagnostique falhas;
- saiba como desfazer a alteração.

Esse é o padrão que transforma uma sequência de exercícios em documentação técnica profissional.
