# 05 - Medidas de Prevenção e Mitigação

## 1. Introdução

Durante os estudos dos cenários FTP, DVWA e SMB, foram analisados riscos relacionados à autenticação, exposição de informações e configurações de serviços de rede.

Este documento apresenta medidas de segurança que podem ajudar a reduzir esses riscos.

## 2. Proteção contra força bruta

Ataques de força bruta utilizam tentativas repetidas para descobrir credenciais de autenticação.

Medidas recomendadas:

- Utilizar senhas fortes e exclusivas.
- Implementar limitação de tentativas.
- Aplicar bloqueios temporários com critérios adequados.
- Utilizar autenticação multifator quando disponível.
- Monitorar tentativas suspeitas.

## 3. Proteção de serviços FTP

- Evitar FTP tradicional quando houver necessidade de proteger credenciais e dados.
- Preferir SFTP ou FTPS.
- Restringir o acesso por endereço IP.
- Desabilitar contas desnecessárias.
- Monitorar registros de acesso.

## 4. Proteção de aplicações web

- Implementar controles contra tentativas automatizadas.
- Utilizar HTTPS.
- Proteger formulários de autenticação.
- Evitar mensagens de erro que exponham informações desnecessárias.
- Manter aplicações e bibliotecas atualizadas.
- Registrar atividades suspeitas.

## 5. Proteção de serviços SMB

- Restringir o acesso aos compartilhamentos.
- Configurar permissões adequadas.
- Desabilitar SMBv1 quando não for necessário.
- Utilizar versões atuais e suportadas do protocolo.
- Monitorar autenticações.
- Restringir portas de acesso por firewall.

## 6. Monitoramento e auditoria

O monitoramento dos registros de eventos permite identificar comportamentos suspeitos, tentativas repetidas de autenticação e possíveis acessos indevidos.

A auditoria periódica ajuda a identificar configurações inadequadas e manter os serviços protegidos.

## 7. Conclusão

A prevenção é uma parte fundamental da segurança da informação.

A utilização de senhas fortes, controle de acesso, monitoramento e atualização dos serviços contribui para reduzir a exposição dos sistemas a ameaças.
