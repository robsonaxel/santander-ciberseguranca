# 03 - Análise de Autenticação DVWA

## 1. Introdução

Neste cenário foi utilizada a aplicação Damn Vulnerable Web Application (DVWA), uma aplicação web desenvolvida para estudos de segurança da informação.

O objetivo foi compreender o funcionamento de formulários de autenticação e os riscos relacionados a tentativas automatizadas de login.

## 2. Ferramentas utilizadas

- Kali Linux
- Medusa
- DVWA

## 3. Funcionamento do cenário

A aplicação DVWA foi utilizada como ambiente de testes para estudar o processo de autenticação em aplicações web.

Foi analisado o comportamento do formulário de login e a importância de mecanismos que dificultem tentativas automatizadas.

## 4. Análise de segurança

O estudo permitiu compreender riscos relacionados a:

- Senhas fracas.
- Ausência de limitação de tentativas.
- Falta de monitoramento de autenticações.
- Proteção insuficiente dos formulários.
- Exposição de informações sobre erros de autenticação.

## 5. Medidas de proteção

- Implementar limitação de tentativas de login.
- Utilizar senhas fortes.
- Adotar autenticação multifator.
- Registrar tentativas suspeitas.
- Implementar controles contra automação abusiva.
- Utilizar HTTPS.

## 6. Evidências

As capturas de tela da aplicação e dos testes serão armazenadas na pasta `evidencias/dvwa/`.

## 7. Conclusão

O cenário permitiu compreender como funcionam os mecanismos de autenticação em aplicações web e a importância de implementar controles de segurança para reduzir riscos de acessos indevidos.
