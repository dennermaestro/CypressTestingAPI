# CypressTestingAPI

Testes de API da ServeRest (https://serverest.dev) com Cypress e JavaScript. São três fluxos em `cypress/e2e/api/`: usuário e login, produto e carrinho.

## Comandos

```bash
npm install
npm test                                                      # headless
npm run open                                                  # interface do Cypress
npx cypress run --spec cypress/e2e/api/user_auth.cy.js        # um arquivo
```

`cart_flow.cy.js` precisa de um administrador em `cypress.env.json`, que não é versionado. Sem ele, o teste falha no login:

```json
{ "admin_email": "<email>", "admin_password": "<senha>" }
```

## Regras

- A ServeRest é pública e compartilhada: outras pessoas criam e apagam dados. Cada teste cria o que usa, com `@faker-js/faker`, e não depende de registro existente nem da quantidade de itens.
- Não faça testes de carga contra ela.
- Use caminhos relativos (`cy.request('POST', '/login', …)`): a `baseUrl` está em `cypress.config.js`. Alguns testes ainda repetem a URL completa.
- Credenciais novas vão em `cypress.env.json`, lidas com `Cypress.env()`, nunca no código.
- Rotas protegidas recebem o token de `/login` no cabeçalho `Authorization`.
- Valide o status e a mensagem ou o corpo. Para testar respostas de erro, use `failOnStatusCode: false`.
- `supportFile` está desligado: comandos customizados exigem ligá-lo antes.
- Arquivos `<recurso>_<fluxo>.cy.js`, com títulos em português.
