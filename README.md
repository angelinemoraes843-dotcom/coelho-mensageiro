# Coelho Mensageiro



Aplicativo de mensagens feito com React, Vite e Base44.



## Código-fonte



[Baixar pacote-fonte preparado para GitHub Pages](./coelho-mensageiro-pronto-para-github-pages.zip)



O workflow do GitHub Actions extrai o pacote, instala as dependências e compila o site. O pacote não inclui credenciais, `.env.local`, `node_modules` nem `dist`.



## GitHub Pages e Base44



O GitHub Pages hospeda a interface; autenticação, mensagens, dados e uploads continuam usando o Base44. O workflow precisa das variáveis de Actions `VITE_BASE44_APP_ID` e `VITE_BASE44_APP_BASE_URL`. As rotas do site são publicadas automaticamente após cada commit em `main`.



Antes de usar os fluxos autenticados, confirme as origens/redirects de login e sincronize os schemas no app Base44. A publicação no Pages não publica nem altera o app Base44.

