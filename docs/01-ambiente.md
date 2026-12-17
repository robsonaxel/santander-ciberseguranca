# 01 - Ambiente de Laboratório

## 1. Introdução

Este laboratório foi desenvolvido para a realização de atividades práticas de cibersegurança, utilizando máquinas virtuais no Oracle VirtualBox.

O ambiente foi configurado para estudar reconhecimento de rede, identificação de serviços, enumeração de informações e mecanismos de autenticação.

## 2. Infraestrutura utilizada

### Máquina 01 - Kali Linux
- **Sistema operacional:** Kali Linux (`kali-linux-2026.3-virtualbox-amd64`)
- **Endereço IP:** `192.168.56.102`
- **Função:** máquina utilizada para auditoria e execução dos testes.
- **Plataforma:** Oracle VirtualBox.

### Máquina 02 - Metasploitable 2
- **Sistema operacional:** Metasploitable 2 (`MS (backup)`)
- **Endereço IP:** `192.168.56.101`
- **Função:** máquina vulnerável utilizada como alvo de laboratório.
- **Serviços estudados:** FTP e SMB.
- **Aplicação web:** DVWA.
- **Plataforma:** Oracle VirtualBox.

## 3. Configuração de rede

- **Tipo de rede:** Host-only (`VirtualBox Host-Only Ethernet Adapter`).
- **Faixa de endereçamento:** `192.168.56.0/24`.
- **Kali Linux:** `192.168.56.102/24` (`eth0`).
- **Metasploitable 2:** `192.168.56.101/24` (`eth0`).

A configuração *Host-only* permite a comunicação entre as máquinas virtuais e o computador hospedeiro, mantendo o laboratório separado da rede externa.

## 4. Verificação de conectividade e descoberta

A descoberta dos hosts ativos na sub-rede foi realizada com o Nmap:

```bash
nmap -n -sn 192.168.56.0/24
nmap -n -v -sV 192.168.56.101
```

## 5. Evidências do ambiente

![Configuração do Kali Linux no VirtualBox](../evidencias/ambiente/ambiente01.png)
![Configuração do Metasploitable 2 no VirtualBox](../evidencias/ambiente/ambiente02.png)
![Endereço IP do Kali Linux (192.168.56.102)](../evidencias/ambiente/ambiente03.png)
![Endereço IP do Metasploitable 2 (192.168.56.101)](../evidencias/ambiente/ambiente04.png)

## 6. Considerações finais

A montagem do laboratório permitiu criar um ambiente controlado para estudar ferramentas de auditoria, serviços de rede e vulnerabilidades relacionadas à autenticação. Todos os testes foram realizados exclusivamente nesse ambiente educacional.