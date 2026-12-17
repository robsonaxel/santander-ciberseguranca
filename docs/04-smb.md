# 04 - Auditoria do Serviço SMB

## 1. Introdução

Neste cenário foi estudado o protocolo **SMB** (portas `139/tcp` e `445/tcp`), utilizado para compartilhamento de arquivos e recursos em redes.

O ambiente Metasploitable 2 (`192.168.56.101`) foi utilizado como sistema de laboratório para analisar informações disponibilizadas pelo serviço e testar mecanismos de autenticação.

## 2. Ferramentas utilizadas

- Kali Linux
- Nmap
- Enum4linux
- Medusa
- SMBClient

## 3. Reconhecimento do serviço

Com o Nmap (`nmap -n -sV -p 21,22,80,445,139 192.168.56.101`), foram identificadas as portas `139/tcp` e `445/tcp` abertas, executando `Samba smbd 3.X - 4.X (workgroup: WORKGROUP)`.

## 4. Enumeração de informações

A enumeração SMB foi executada com o `enum4linux`, salvando a saída em arquivo para análise posterior:

```bash
enum4linux -a 192.168.56.101 | tee enum4_output.txt
```

Informações observadas durante o teste:
- Nome do domínio/grupo de trabalho: `WORKGROUP`.
- Sessão nula permitida (`username '', password ''`).
- Enumeração de SIDs, usuários e grupos locais do sistema (ex.: `msfadmin`, `user`, `service`, `root`, entre outros).
- Etapa de enumeração de compartilhamentos.

## 5. Análise de autenticação (*Password Spraying*)

Com base nos usuários levantados, foram criadas as wordlists `smb_users.txt` e `senhas_spray.txt` e executado o teste com o Medusa no módulo `smbnt`:

```bash
echo -e "user\nmsfadmin\nservice" > smb_users.txt
echo -e "password\n123456\nWelcom123\nmsfadmin" > senhas_spray.txt
medusa -h 192.168.56.101 -U smb_users.txt -P senhas_spray.txt -M smbnt -t 2 -T 50
```

**Resultado obtido:**
- `ACCOUNT FOUND: [smbnt] Host: 192.168.56.101 User: msfadmin Password: msfadmin [SUCCESS (ADMIN$ - Access Allowed)]`.

## 6. Consulta de compartilhamentos

O comando para validação e consulta de compartilhamentos via `smbclient` é:

```bash
smbclient -L //192.168.56.101 -U msfadmin
```

## 7. Riscos de segurança

- Compartilhamentos com permissões inadequadas.
- Exposição desnecessária de informações via sessão nula.
- Contas com senhas fracas ou previsíveis.
- Ausência de monitoramento de autenticação.
- Serviços SMB desatualizados ou mal configurados.

## 8. Medidas de proteção

- Restringir o acesso aos compartilhamentos e aplicar o princípio do menor privilégio.
- Desabilitar sessões anônimas/nulas quando não forem necessárias.
- Utilizar senhas fortes e exclusivas.
- Desabilitar protocolos SMB obsoletos (como SMBv1).
- Monitorar tentativas de autenticação.
- Manter os sistemas atualizados e restringir o acesso via firewall.

## 9. Evidências

![Enumeração inicial com enum4linux](../evidencias/smb/smb01.png)
![Listagem de usuários e grupos via SID](../evidencias/smb/smb02.jpg)
![Usuários enumerados e enumeração de compartilhamentos](../evidencias/smb/smb03.png)
![Wordlists e execução do Medusa no serviço SMB](../evidencias/smb/smb04.jpg)

## 10. Conclusão

O estudo do SMB demonstrou como a enumeração combinada com técnicas de *password spraying* pode expor contas com senhas fracas, reforçando a importância de restringir permissões, desabilitar sessões nulas e monitorar acessos.