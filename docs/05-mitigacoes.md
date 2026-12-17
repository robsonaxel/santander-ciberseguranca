# 05 - Medidas de Prevenção e Mitigação

## 1. Introdução

Durante os estudos dos cenários FTP, DVWA e SMB, foram analisados riscos relacionados à autenticação, exposição de informações e configurações de serviços de rede. Este documento consolida as principais medidas de segurança recomendadas.

## 2. Proteção contra força bruta e *password spraying*

- Utilizar senhas fortes, longas e exclusivas.
- Implementar limitação de tentativas (*rate limiting*).
- Aplicar bloqueios temporários de conta com critérios adequados.
- Utilizar autenticação multifator (MFA) sempre que disponível.
- Monitorar e alertar sobre tentativas suspeitas de login.

## 3. Proteção de serviços FTP

- Evitar FTP tradicional quando houver necessidade de proteger credenciais e dados.
- Preferir **SFTP** ou **FTPS**.
- Restringir o acesso por endereço IP / firewall.
- Desabilitar contas desnecessárias e acesso anônimo.
- Monitorar registros de acesso.

## 4. Proteção de aplicações web

- Implementar controles contra tentativas automatizadas (*rate limiting*, CAPTCHA, WAF).
- Utilizar **HTTPS** em todo o tráfego de autenticação.
- Proteger formulários contra enumeração de usuários e erros verbosos.
- Manter aplicações, frameworks e bibliotecas atualizadas.
- Registrar atividades suspeitas em logs centralizados.

## 5. Proteção de serviços SMB

- Restringir o acesso aos compartilhamentos aplicando o princípio do menor privilégio.
- Desabilitar sessões nulas/anônimas.
- Desabilitar SMBv1 e utilizar versões atuais e suportadas do protocolo.
- Monitorar logs de autenticação e acesso a compartilhamentos.
- Restringir as portas `139/tcp` e `445/tcp` por firewall.

## 6. Monitoramento e auditoria

O monitoramento contínuo dos registros de eventos permite identificar comportamentos suspeitos, tentativas repetidas de autenticação e possíveis acessos indevidos. Auditorias periódicas ajudam a manter os serviços atualizados e corretamente configurados.

## 7. Conclusão

A prevenção é parte essencial da segurança da informação. A combinação de senhas fortes, controle de acesso, protocolos criptografados, monitoramento e atualização constante reduz significativamente a exposição dos sistemas.