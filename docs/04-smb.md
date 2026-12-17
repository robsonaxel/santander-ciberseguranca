# 04 - Auditoria do Serviço SMB

## 1. Introdução

Neste cenário foi estudado o protocolo SMB, utilizado para compartilhamento de arquivos e recursos em redes.

O ambiente Metasploitable 2 foi utilizado como sistema de laboratório para analisar informações disponibilizadas pelo serviço.

## 2. Ferramentas utilizadas

- Kali Linux
- Nmap
- Enum4linux
- Medusa
- SMBClient

## 3. Reconhecimento do serviço

Foi utilizado o Nmap para identificar serviços e portas disponíveis no ambiente.

O objetivo foi verificar a presença do serviço SMB e obter informações sobre sua disponibilidade.

## 4. Enumeração de informações

O Enum4linux foi utilizado para realizar a enumeração de informações relacionadas ao serviço SMB.

Durante o estudo, foram analisados os tipos de informações que podem ser disponibilizadas pelo serviço, incluindo informações sobre usuários e compartilhamentos, conforme as permissões existentes.

## 5. Análise de autenticação

O Medusa foi utilizado no estudo dos mecanismos de autenticação SMB.

A atividade permitiu compreender os riscos relacionados a senhas fracas e tentativas automatizadas de autenticação.

Também foi estudado o conceito de password spraying, que consiste em testar uma mesma senha em diferentes contas.

## 6. Consulta de compartilhamentos

O SMBClient foi utilizado para compreender a comunicação com o serviço e consultar os compartilhamentos disponibilizados pelo servidor.

## 7. Riscos de segurança

- Compartilhamentos com permissões inadequadas.
- Exposição desnecessária de informações.
- Contas com senhas fracas.
- Ausência de monitoramento de autenticação.
- Serviços SMB desatualizados ou mal configurados.

## 8. Medidas de proteção

- Restringir o acesso aos compartilhamentos.
- Aplicar permissões adequadas aos usuários.
- Utilizar senhas fortes.
- Desabilitar protocolos SMB obsoletos.
- Monitorar tentativas de autenticação.
- Manter os sistemas atualizados.
- Restringir o acesso ao serviço por firewall.

## 9. Evidências

As capturas de tela da enumeração e análise do serviço serão armazenadas na pasta `evidencias/smb/`.

## 10. Conclusão

O estudo do SMB permitiu compreender a importância do controle de acesso aos compartilhamentos de rede e os riscos relacionados à exposição de informações e autenticação inadequada.
