# Santander - Cibersegurança do Zero à Prática

Projeto prático desenvolvido durante a formação **Santander - Cibersegurança do Zero à Prática**, oferecida pela **DIO (Digital Innovation One)**.

> **Aviso de segurança:** Todos os testes foram realizados exclusivamente em um ambiente de laboratório controlado e isolado (rede *Host-only* no Oracle VirtualBox), para fins estritamente educacionais. Nenhum sistema de terceiros foi utilizado como alvo.

## Sobre o projeto

Este projeto aplica conhecimentos de cibersegurança por meio de testes práticos de reconhecimento de rede, enumeração de serviços, simulação de ataques de força bruta / *password spraying* e análise de medidas de prevenção.

Foram trabalhados três cenários principais:
1. **FTP** (`21/tcp` – `vsftpd 2.3.4`)
2. **DVWA** (`80/tcp` – aplicação web vulnerável em `/dvwa/login.php`)
3. **SMB** (`139/tcp` e `445/tcp` – `Samba smbd 3.X - 4.X`)

## Objetivos

- Compreender ataques de força bruta e *password spraying* em diferentes serviços (FTP, Web e SMB).
- Utilizar o Kali Linux, Nmap, Enum4linux e Medusa para auditoria de segurança em ambiente controlado.
- Documentar processos técnicos, comandos, wordlists e validações de forma clara e estruturada.
- Reconhecer vulnerabilidades comuns e propor medidas de mitigação.
- Utilizar o GitHub como portfólio técnico.

## Ambiente de laboratório

| Máquina / Recurso | Sistema / Plataforma | Endereço IP | Função |
|---|---|---|---|
| Kali Linux | `kali-linux-2026.3-virtualbox-amd64` | `192.168.56.102` | Máquina de auditoria e testes |
| Metasploitable 2 (`MS`) | Ubuntu (64-bit) / Metasploitable | `192.168.56.101` | Alvo vulnerável (FTP, SMB e DVWA) |
| Rede | Oracle VirtualBox (*Host-only*) | `192.168.56.0/24` | Rede isolada do laboratório |

## Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| **Nmap** | Descoberta de hosts, portas abertas e detecção de versões |
| **Medusa** | Auditoria de mecanismos de autenticação (FTP, HTTP e SMB) |
| **Enum4linux** | Enumeração de informações SMB/NetBIOS |
| **FTP Client** | Conexão e validação manual de acesso ao serviço FTP |
| **SMBClient** | Consulta de compartilhamentos SMB |

## Estrutura do projeto

```text
santander-ciberseguranca/
├── README.md
├── docs/
│   ├── 01-ambiente.md
│   ├── 02-ftp.md
│   ├── 03-dvwa.md
│   ├── 04-smb.md
│   ├── 05-mitigacoes.md
│   └── 06-ferramentas-utilizadas.md
├── evidencias/
│   ├── ambiente/
│   │   ├── ambiente01.png
│   │   ├── ambiente02.png
│   │   ├── ambiente03.png
│   │   └── ambiente04.png
│   ├── ftp/
│   │   ├── inicio01.png
│   │   ├── inicio02.png
│   │   ├── inicio03.png
│   │   ├── inicio04.png
│   │   ├── inicio05.png
│   │   ├── inicio06.png
│   │   ├── ftp01.png
│   │   ├── ftp02.jpg
│   │   └── ftp03.jpg
│   ├── dvwa/
│   │   ├── dvwa01.png
│   │   ├── dvwa02.png
│   │   ├── dvwa03.png
│   │   └── dvwa04.png
│   └── smb/
│       ├── smb01.png
│       ├── smb02.jpg
│       ├── smb03.png
│       ├── smb04.jpg
|       └── smb05.jpg
└── wordlists/
    ├── users.txt
    ├── pass.txt
    ├── smb_users.txt
    └── senhas_spray.txt
```

## Documentação detalhada

- [01 - Ambiente de Laboratório](docs/01-ambiente.md)
- [02 - Auditoria do Serviço FTP](docs/02-ftp.md)
- [03 - Análise de Autenticação DVWA](docs/03-dvwa.md)
- [04 - Auditoria do Serviço SMB](docs/04-smb.md)
- [05 - Medidas de Prevenção e Mitigação](docs/05-mitigacoes.md)
- [06 - Ferramentas Utilizadas](docs/06-ferramentas-utilizadas.md)

## Aprendizados

A realização deste projeto permitiu desenvolver conhecimentos práticos sobre reconhecimento de rede, enumeração de serviços, auditoria de autenticação e análise crítica de resultados de ferramentas (incluindo identificação de falsos positivos). Também reforçou a importância de medidas preventivas como senhas fortes, limitação de tentativas, desativação de protocolos inseguros e monitoramento contínuo de logs.

---
**Formação:** Santander - Cibersegurança do Zero à Prática  
**Plataforma:** DIO - Digital Innovation One
