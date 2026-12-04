# Coelho Mensageiro



Aplicativo de mensagens feito com React, Vite e Base44.



## Código-fonte



O código completo está no arquivo `coelho-mensageiro-source.zip`. O workflow do GitHub Actions o extrai, instala as dependências e compila o site para GitHub Pages. O pacote exclui credenciais, `.env.local`, `node_modules` e `dist`.



## GitHub Pages e Base44



O site publicado usa o Base44 para autenticação, mensagens, dados e uploads. Configure as variáveis de Actions `VITE_BASE44_APP_ID` e `VITE_BASE44_APP_BASE_URL` nas configurações do repositório, selecione GitHub Actions como fonte em Settings → Pages e sincronize os schemas do app no Base44 antes de usar os fluxos autenticados.

