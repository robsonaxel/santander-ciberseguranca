# 🔐 Santander - Cibersegurança do Zero à Prática

Projeto desenvolvido durante a formação **Santander - Cibersegurança do Zero à Prática**, oferecida pela [DIO](https://www.dio.me/).

## 📌 Sobre o projeto

Este projeto tem como objetivo aplicar conhecimentos de cibersegurança por meio de testes práticos em um ambiente de laboratório controlado.

Foram realizados testes de auditoria utilizando Kali Linux, Metasploitable 2 e DVWA, com foco na identificação de serviços, enumeração de informações e análise de mecanismos de autenticação.

Os cenários trabalhados envolveram os protocolos FTP e SMB, além de uma aplicação web vulnerável (DVWA).

## 🎯 Objetivos

- Compreender o funcionamento de ataques de força bruta.
- Estudar vulnerabilidades relacionadas à autenticação.
- Conhecer ferramentas utilizadas em auditorias de segurança.
- Identificar serviços e portas disponíveis em uma rede.
- Analisar a exposição de informações em serviços SMB.
- Conhecer medidas de prevenção e mitigação.

## 🖥️ Ambiente de laboratório

O ambiente foi construído utilizando máquinas virtuais no Oracle VirtualBox.

**Sistemas e aplicações:**
- Kali Linux: máquina utilizada para os testes de auditoria.
- Metasploitable 2: sistema vulnerável utilizado como ambiente de estudos.
- DVWA: aplicação web vulnerável utilizada para testes de segurança.
- VirtualBox: plataforma de virtualização.

## 🛠️ Ferramentas utilizadas

| Ferramenta | Finalidade |
|---|---|
| Nmap | Reconhecimento de rede e identificação de serviços |
| Medusa | Auditoria de mecanismos de autenticação |
| Enum4linux | Enumeração de informações SMB |
| FTP Client | Acesso e interação com o serviço FTP |
| SMBClient | Consulta de compartilhamentos SMB |

## 🧪 Cenários realizados

### 1. FTP

Estudo do serviço FTP, identificação do serviço no ambiente de laboratório e análise do processo de autenticação.

**Ferramentas:** Nmap e Medusa.

### 2. DVWA

Testes em formulário de autenticação de uma aplicação web vulnerável, estudando os riscos relacionados a tentativas automatizadas de login.

**Ferramenta:** Medusa.

### 3. SMB

Estudo do protocolo SMB, enumeração de informações disponibilizadas pelo serviço e análise de mecanismos de autenticação e compartilhamento.

**Ferramentas:** Nmap, Enum4linux, Medusa e SMBClient.

## 🛡️ Medidas de prevenção e mitigação

Durante os estudos, foram consideradas as seguintes medidas de segurança:

- Utilização de senhas fortes e exclusivas.
- Limitação de tentativas de autenticação.
- Bloqueio temporário ou outras proteções contra tentativas suspeitas.
- Monitoramento de logs de autenticação.
- Restrição de acesso aos serviços de rede.
- Desativação de serviços desnecessários.
- Configuração segura dos compartilhamentos SMB.
- Utilização de HTTPS em aplicações web.

## 📚 Aprendizados

A realização deste projeto permitiu desenvolver conhecimentos práticos sobre ferramentas de auditoria, reconhecimento de rede, enumeração de serviços e segurança de autenticação.

Também possibilitou compreender a importância da identificação de vulnerabilidades e da aplicação de medidas preventivas para proteger sistemas e serviços de rede.

## 📁 Estrutura do projeto

```text
santander-ciberseguranca/
│
├── README.md
│
├── docs/
│   ├── 01-ambiente.md
│   ├── 02-ftp.md
│   ├── 03-dvwa.md
│   ├── 04-smb.md
│   ├── 05-mitigacoes.md
│   └── ferramentas-utilizadas.md
│
└── evidencias/
    ├── ambiente/
    ├── ftp/
    ├── dvwa/
    └── smb/
```

## ⚠️ Aviso de segurança

Todos os testes foram realizados em ambiente de laboratório controlado, exclusivamente para fins educacionais. Nenhum sistema de terceiros foi utilizado como alvo.

---

**Formação:** Santander - Cibersegurança do Zero à Prática

**Plataforma:** DIO - Digital Innovation One
