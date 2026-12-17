# 03 - Análise de Autenticação DVWA

## 1. Introdução

Neste cenário foi utilizada a aplicação **Damn Vulnerable Web Application (DVWA)**, hospedada no Metasploitable 2 (`http://192.168.56.101/dvwa/login.php`), para estudos de segurança da informação.

O objetivo foi compreender o funcionamento de formulários de autenticação web e os riscos relacionados a tentativas automatizadas de login.

## 2. Ferramentas utilizadas

- Kali Linux
- Medusa (v2.3)
- Navegador com DevTools (aba *Network*)
- DVWA

## 3. Funcionamento do cenário

Pelas ferramentas de desenvolvedor do navegador (*Network*), foi inspecionada a requisição `POST` enviada ao formulário `/dvwa/login.php`:
- Campos enviados: `username`, `password` e `Login=Login`.
- Comportamento em falha: redirecionamento (`302`) e exibição da mensagem `Login failed`.

Em seguida, foram criadas as wordlists `users.txt` e `pass.txt` e executado o teste com o Medusa:

```bash
echo -e "user\nmsfadmin\nadmin\nroot" > users.txt
echo -e "123456\npassword\nqwerty\nmsfadmin" > pass.txt
medusa -h 192.168.56.101 -U users.txt -P pass.txt -M http \
  -m PAGE:'/dvwa/login.php' \
  -m FORM:'username=^USER^&password=^PASS^&Login' \
  -m 'FAIL=Login failed' -t 6
```

## 4. Observação técnica importante (falsos positivos)

Durante a execução registrada nas capturas `dvwa02.png` e `dvwa03.png`, o Medusa v2.3 exibiu avisos:

```text
WARNING: Invalid method: PAGE.
WARNING: Invalid method: FORM.
WARNING: Invalid method: FAIL=Login failed.
```

Como esses parâmetros não foram reconhecidos pelo módulo `http`, o filtro de falha não foi aplicado corretamente e a ferramenta marcou múltiplas combinações como `[SUCCESS]` (falsos positivos). Essa análise reforça a importância de validar manualmente os resultados obtidos por ferramentas automatizadas.

## 5. Validação manual

O acesso à aplicação DVWA foi validado diretamente no navegador em `http://192.168.56.101/dvwa/index.php`, utilizando credenciais válidas (`admin` / `password`), conforme registrado em `dvwa04.png`.

## 6. Análise de segurança

O estudo permitiu compreender riscos relacionados a:
- Senhas fracas e credenciais padrão.
- Ausência de limitação de tentativas (*rate limiting*).
- Falta de monitoramento de autenticações.
- Proteção insuficiente dos formulários contra automação abusiva.
- Exposição de informações sobre erros de autenticação.

## 7. Medidas de proteção

- Implementar limitação de tentativas de login e bloqueio temporário.
- Utilizar senhas fortes e remover credenciais padrão.
- Adotar autenticação multifator (MFA).
- Registrar e alertar sobre tentativas suspeitas.
- Implementar controles contra automação abusiva (ex.: CAPTCHA / WAF).
- Utilizar HTTPS.

## 8. Evidências

![Formulário de login DVWA e requisição POST no DevTools](../evidencias/dvwa/dvwa01.png)
![Execução do Medusa contra o DVWA com avisos de parâmetro](../evidencias/dvwa/dvwa02.png)
![Saída do Medusa apresentando falsos positivos](../evidencias/dvwa/dvwa03.png)
![Acesso autenticado validado no DVWA](../evidencias/dvwa/dvwa04.png)

## 9. Conclusão

O cenário permitiu compreender o funcionamento dos mecanismos de autenticação em aplicações web, a importância da validação manual das saídas de ferramentas e a necessidade de controles de segurança para mitigar tentativas automatizadas.