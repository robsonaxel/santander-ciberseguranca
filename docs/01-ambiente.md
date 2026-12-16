# 01 - Ambiente de Laboratório

## 1. Introdução

Este laboratório foi desenvolvido para a realização de atividades práticas de cibersegurança, utilizando máquinas virtuais no Oracle VirtualBox.

O ambiente foi configurado para estudar reconhecimento de rede, identificação de serviços, enumeração de informações e mecanismos de autenticação.

## 2. Infraestrutura utilizada

### Máquina 01 - Kali Linux

- Sistema operacional: Kali Linux
- Endereço IP: 192.168.56.102
- Função: máquina utilizada para auditoria e execução dos testes.
- Plataforma: Oracle VirtualBox.

### Máquina 02 - Metasploitable 2

- Sistema operacional: Metasploitable 2
- Endereço IP: 192.168.56.101
- Função: máquina vulnerável utilizada como alvo de laboratório.
- Serviços estudados: FTP e SMB.
- Aplicação web: DVWA.
- Plataforma: Oracle VirtualBox.

## 3. Configuração de rede

- Tipo de rede: Host-only.
- Faixa de endereçamento: 192.168.56.0/24.
- Kali Linux: 192.168.56.102.
- Metasploitable 2: 192.168.56.101.

A configuração Host-only permite a comunicação entre as máquinas virtuais e o computador hospedeiro, mantendo o laboratório separado da rede externa, conforme a configuração do VirtualBox.

## 4. Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Nmap | Reconhecimento de rede e serviços |
| Medusa | Auditoria de autenticação |
| Enum4linux | Enumeração SMB |
| FTP Client | Acesso ao serviço FTP |
| SMBClient | Consulta de compartilhamentos SMB |

## 5. Cenários realizados

Foram realizados três cenários de estudo:

1. FTP: análise do serviço de transferência de arquivos.
2. DVWA: análise do formulário de autenticação web.
3. SMB: análise do serviço de compartilhamento de arquivos.

## 6. Comunicação entre as máquinas

A comunicação entre o Kali Linux e o Metasploitable 2 foi utilizada para realizar os testes no ambiente controlado.

O reconhecimento da rede foi realizado com o Nmap.

## 7. Considerações finais

A montagem do laboratório permitiu criar um ambiente controlado para estudar ferramentas de auditoria, serviços de rede e vulnerabilidades relacionadas à autenticação.

Todos os testes foram realizados exclusivamente nesse ambiente educacional.
