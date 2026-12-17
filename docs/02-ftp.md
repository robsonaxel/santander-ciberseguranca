# 02 - Auditoria do Serviço FTP

## 1. Introdução

Neste cenário foi estudado o serviço FTP disponível no ambiente Metasploitable 2.

O objetivo foi compreender o funcionamento do protocolo, identificar o serviço na rede e analisar seu mecanismo de autenticação.

## 2. Ferramentas utilizadas

- Kali Linux
- Nmap
- Medusa
- Cliente FTP

## 3. Reconhecimento do serviço

Foi utilizado o Nmap para identificar os serviços disponíveis no ambiente de laboratório.

O reconhecimento permitiu verificar a existência do serviço FTP e obter informações sobre sua disponibilidade e versão, quando identificada.

## 4. Análise de autenticação

O Medusa foi utilizado durante o estudo dos mecanismos de autenticação do serviço.

A atividade permitiu compreender como tentativas automatizadas podem representar riscos quando um serviço utiliza credenciais fracas ou não possui mecanismos adequados de proteção.

## 5. Acesso ao FTP

Também foi utilizado o cliente FTP disponível no terminal Linux para compreender o processo de conexão e autenticação no serviço.

O acesso depende de credenciais válidas configuradas no servidor.

## 6. Riscos identificados no estudo

- Utilização de senhas fracas.
- Ausência de proteção contra tentativas repetidas.
- Exposição de informações durante a autenticação em FTP tradicional.
- Possibilidade de acesso indevido quando existem credenciais comprometidas.

## 7. Medidas de proteção

- Preferir SFTP ou FTPS em vez de FTP tradicional.
- Utilizar senhas fortes.
- Restringir o acesso ao serviço.
- Monitorar registros de autenticação.
- Desabilitar contas desnecessárias.

## 8. Evidências

As capturas de tela do reconhecimento e da análise do serviço serão armazenadas na pasta `evidencias/ftp/`.

## 9. Conclusão

O estudo do FTP permitiu compreender o funcionamento de um serviço de transferência de arquivos e os riscos relacionados à autenticação e à transmissão de informações sem criptografia adequada.
