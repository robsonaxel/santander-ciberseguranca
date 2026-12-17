# 06 - Ferramentas Utilizadas

## Nmap
Ferramenta utilizada para reconhecimento de rede e identificação de serviços.

Principais recursos estudados:
- Descoberta de hosts ativos (`-sn`).
- Varredura sem resolução DNS (`-n`) e modo verboso (`-v`).
- Identificação de portas específicas (`-p`).
- Detecção de versões de serviços (`-sV`).

## Medusa
Ferramenta utilizada para auditoria de mecanismos de autenticação. Foi aplicada nos cenários FTP (`-M ftp`), HTTP/DVWA (`-M http`) e SMB (`-M smbnt`), permitindo compreender os riscos de tentativas automatizadas e a importância de validar resultados.

## Enum4linux
Ferramenta utilizada para enumeração de informações relacionadas a serviços SMB/NetBIOS, permitindo analisar grupo de trabalho, sessões nulas, SIDs, usuários, grupos e compartilhamentos.

## FTP Client
Cliente de linha de comando utilizado para estabelecer conexão com servidores FTP e validar manualmente credenciais de acesso.

## SMBClient
Cliente utilizado para interagir com serviços SMB e consultar compartilhamentos disponibilizados pelo servidor.

## VirtualBox
Software de virtualização utilizado para executar as máquinas virtuais do laboratório em rede isolada (*Host-only*).

## Kali Linux
Distribuição Linux utilizada como plataforma de auditoria, reunindo ferramentas voltadas à segurança da informação.