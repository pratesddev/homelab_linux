# LAB-01 — Instalação e primeiro boot

## Objetivo
Instalar uma imagem Linux compatível com a placa e validar a inicialização.
## Pré-requisitos
computador com leitor microSD, cartão de 64 GB, fonte adequada, cabo Ethernet e, idealmente, HDMI/teclado para o primeiro boot.
## Conceitos

## Procedimento
1. Consulte https://armbian.com/boards/orangepi4pro e confirme que o modelo exibido é Orange Pi 4 Pro.
2. Escolha uma imagem Server/Minimal disponível para a placa. Leia as notas de versão, data de build, kernel e eventuais instruções especiais.
3. Baixe a imagem e a soma SHA, quando disponível. Verifique a integridade conforme as instruções publicadas.
4. Grave a imagem com Armbian Imager ou Balena Etcher. Confirme duas vezes o dispositivo de destino: a gravação apaga o cartão.
5. Insira o microSD, conecte Ethernet e alimentação. Use HDMI/teclado se necessário.
6. Complete o assistente inicial, defina senha forte e crie/valide usuário administrativo.
7. Aguarde o primeiro boot e registre a versão instalada.
## Resultado esperado

## Resultado obtido
cat /etc/os-release
uname -a
uname -m
hostnamectl
uptime
free -h
lsblk -f
df -hT
ip -br addr
## Troubleshooting

## Evidências

## Aprendizados


Vou copiar o arquivo relatório.txt dentro do orange pi com as comprovações