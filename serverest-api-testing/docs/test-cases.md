# Casos de teste

| ID | Título | Pré-condição | Dados de Entrada | Resultado esperado | Resultado | Status | Evidência | Bug/Observação | Tipo de Fluxo |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| CT-01 | Cadastrar usuário administrador com credenciais válidas. | Nome, e-mail, senha válidos e administrador = true. | Nome: Adm QA r5v8;
E-mail: [adm.r5v8@qa.com.br](mailto:adm.r5v8@qa.com.br);
Senha: Adm@2026;
Administrador: True. | 201,  _id. | 201, `"Cadastro realizado com sucesso"` e `_id` | Passou | `../evidencias/usuarios/CT-01.png` |  | Principal |
| CT-02 | Cadastrar com e-mail existente. | E-mail do CT-01. | Nome: Duplicado r5v8;
E-mail: [adm.r5v8@qa.com.br](mailto:adm.r5v8@qa.com.br);
Senha: Dup@2026;
Administrador: False. | 400,  **`"Este email já está sendo usado"`** | 400, `"Este email já está sendo usado”` | Passou | `../evidencias/usuarios/CT-02.png` |  | Exceção |
| CT-03 | Cadastrar com credenciais inválidas. | Nome e senha vazios, e-mail sem @. | Nome: vazio;
E-mail: [comum.r5v8qa.com.br](http://comum.r5v8qa.com.br/);
Senha: vazio;
Administrador: True. | 400, **`"nome": "nome não pode ficar em branco",
 "email": "email deve ser um email válido",
 "password": "password não pode ficar em branco"`** | 400, **`"nome": "nome não pode ficar em branco",
 "email": "email deve ser um email válido",
 "password": "password não pode ficar em branco"`** | Passou | `../evidencias/usuarios/CT-03.png` |  | Exceção |
| CT-04 | Consultar usuário por ID válido. | ID do CT-01. | ID do CT-01. | 200, dados do usuário. | 200, `{
"nome": "Adm QA r5v8",
"email": "[adm.r5v8@qa.com.br](mailto:adm.r5v8@qa.com.br)",
"password": "Adm@2026",
"administrador": "true",
"_id": "oeMC0B2zjvgCBgIx"
}` | Passou | `../evidencias/usuarios/CT-04.png` | BUG-001 | Principal |
| CT-05 | Consultar usuário por ID inexistente. | ID com formato válido que não existe. | ID: Zx9Kp2Lm4Qw7Rt1V | 400 e **`"Usuário não encontrado"`**. | 400, `"Usuário não encontrado”` | Passou  | `../evidencias/usuarios/CT-05.png` |  | Exceção |
| CT-06 | Login com credenciais válidas. | Credenciais do CT-01. | E-mail: [adm.r5v8@qa.com.br](mailto:adm.r5v8@qa.com.br);
Senha: Adm@2026. | 200, **`"Login realizado com sucesso"`**
e Token Bearer. | 200, `"Login realizado com sucesso”` e 
`"authorization”` | Passou | `../evidencias/login/CT-06.png` |  | Principal |
| CT-07 | Login com senha incorreta. | E-mail CT-01 com senha incorreta. | E-mail: [adm.r5v8@qa.com.br](mailto:adm.r5v8@qa.com.br);
Senha: Errada@99 | 401, **`"Email e/ou senha inválidos"`** | 401, `"Email e/ou senha inválidos”` | Passou | `../evidencias/login/CT-07.png` |  | Exceção |
| CT-08 | Excluir usuário sem carrinho como administrador. | Usuário autenticado sem produtos adicionados ao carrinho. | CT-01;
Nome: Excluir Sem Carrinho r5v8;
E-mail: [excluir.r5v8@qa.com.br](mailto:excluir.r5v8@qa.com.br); 
Senha: Excl@2026; 
Administrador: false. | 200, `“Registro excluído com sucesso”` | 200,  `"Registro excluído com sucesso"`
 | Passou | `../evidencias/usuarios/CT-08.png` |  | Principal |
| CT-09 | Excluir usuário com carrinho como administrador. | Usuário autenticado e com produto previamente adicionado ao carrinho. | CT-01;
Nome: Comum Com Carrinho r5v8; 
E-mail: [carrinho.r5v8@qa.com.br](mailto:carrinho.r5v8@qa.com.br); 
Senha: Carr@2026; 
Administrador: false; 
Carrinho com 1 unidade de P2 (Teclado QA r5v8) | 400 e **`"Não é permitido excluir usuário com carrinho cadastrado"`** | 400, `"Não é permitido excluir usuário com carrinho cadastrado”` | Passou | `../evidencias/usuarios/CT-09.png` |  | Exceção |
| CT-10 | Cadastrar produto como administrador. | Usuário autenticado. | CT-01;
Nome: Mouse QA r5v8;
Preço: 150;
Descrição: Mouse sem fio;
Quantidade: 10. | 201, _id. | 201, `"Cadastro realizado com sucesso” "Y9dL9Z0mvVWR5w0S”` | Passou | `../evidencias/produtos/CT-10.png` |  | Principal |
| CT-11 | Cadastrar produto sem token authorization. | Usuário sem token authorization. | Headers sem o Authorization;
Nome: Produto Sem Token r5v8;
Preço: 100;
Descrição: Teste;
Quantidade: 5. | 401, `"Token de acesso ausente, inválido, expirado ou usuário do token não existe mais”` | 401, `"Token de acesso ausente, inválido, expirado ou usuário do token não existe mais”` | Passou | `../evidencias/produtos/CT-11.png` |  | Exceção |
| CT-12 | Cadastrar produto com nome duplicado como administrador. | Usuário autenticado e mesmo nome do CT-10. | CT-01 e CT-10. | 400, **`"Já existe produto com esse nome"`**. | 400, `"Já existe produto com esse nome”` | Passou | `../evidencias/produtos/CT-12.png` |  | Exceção |
| CT-13 | Buscar produto com ID válido. | Produto cadastrado com ID válido. | ID CT-10 | 200, dados do produto. | 200, `"nome": "Mouse QA r5v8",
"preco": 150,
"descricao": "Mouse sem fio",
"quantidade": 10,
"_id": "Y9dL9Z0mvVWR5w0S”` | Passou | `../evidencias/produtos/CT-13.png` |  | Principal |
| CT-14 | Buscar produto com ID inexistente. | Produto inexistente. | ID: Qa9Wm3Xr7Tz2Ld5N | 400, **`"Produto não encontrado"`** | 400, **`"Produto não encontrado"`** | Passou | `../evidencias/produtos/CT-14.png` |  | Exceção |
| CT-15 | Excluir produto que faz parte de um carrinho como administrador. | Usuário autenticado e um produto pertencente a um carrinho. | CT-06;
Teclado QA r5v8 | 400,
**`"Não é permitido excluir produto que faz parte de carrinho"`** | 400, `"Não é permitido excluir produto que faz parte de carrinho", id` | Passou | `../evidencias/produtos/CT-15.png` |  | Exceção |
| CT-16 | Excluir produto que não faz parte de um carrinho como administrador. | Usuário autenticado e um produto que não faz parte de carrinho. | CT-06;
Produto Excluir r5v8; | 200, **`"Registro excluído com sucesso"`** | 200, `"Registro excluído com sucesso”` | Passou | `../evidencias/produtos/CT-16.png` |  | Principal |
| CT-17 | Excluir produto sem token authorization. | Usuário sem token authorization. | Headers sem o Authorization;
Produto P2. | 401, **`"Token de acesso ausente, inválido, expirado ou usuário do token não existe mais"`** | 401, `"Token de acesso ausente, inválido, expirado ou usuário do token não existe mais”` | Passou | `../evidencias/produtos/CT-17.png` |  | Exceção |
| CT-18 | Editar produto com nome existente como administrador. | Usuário autenticado e nome já cadastrado. | PUT no ID do CT-10 com:
Nome: Teclado QA r5v8; 
Preço: 150; 
Descrição: Mouse sem fio; 
Quantidade: 10. | 400,
**`"Já existe produto com esse nome"`** | 400, **`"Já existe produto com esse nome"`** | Passou | `../evidencias/produtos/CT-18.png` |  | Exceção |
| CT-19 | Editar produto inexistente como administrador. | Usuário autenticado e produto inexistente. | ID: Hn4Vb8Zc2Xk6Pq9S; 
Nome: Produto Via PUT r5v8; 
Preço: 60; 
Descrição: Criado pelo PUT; 
Quantidade: 3. | 201, **`"Cadastro realizado com sucesso"`** | 201, `"Cadastro realizado com sucesso”, id` | Passou | `../evidencias/produtos/CT-19.png` |  | Alternativa |
| CT-20 | Editar produto sem token authorization. | Usuário sem token authorization. | Headers sem o Authorization;
Nome: Mouse QA r5v8 editado; 
Preço: 160; 
Descrição: Mouse sem fio; 
Quantidade: 10. | 401,**`"Token de acesso ausente, inválido, expirado ou usuário do token não existe mais"`** | 401, `"Token de acesso ausente, inválido, expirado ou usuário do token não existe mais”` | Passou | `../evidencias/produtos/CT-20.png` |  | Exceção |
| CT-21 | Cadastrar carrinho como administrador | Usuário do CT-06, 3 unidades do produto do CT-10. | CT-06;
Produto: Mouse QA r5v8;
Quantidade: 3. | 201, **`"Cadastro realizado com sucesso"`** | 201, `"Cadastro realizado com sucesso” 
"i862cx3ryrP8P6qT”` | Passou | `../evidencias/carrinhos/CT-21.png` |  | Principal |
| CT-22 | Estoque reduz ao criar carrinho. | CT-21. | Produto: Mouse QA r5v8;
Quantidade: 3. | Estoque reduz para 7 unidades. | 200, `{
"nome": "Mouse QA r5v8",
"preco": 150,
"descricao": "Mouse sem fio",
"quantidade": 7,
"_id": "Y9dL9Z0mvVWR5w0S"
}` | Passou | `../evidencias/produtos/CT-22.png` |  | Principal |
| CT-23 | Cadastrar mais de um carrinho por usuário como administrador. | CT-21. | CT-06;
Produto: Mouse QA r5v8;
Quantidade: 1. | 400,  `“**Não é permitido ter mais de 1 carrinho"**` | 400, `"Não é permitido ter mais de 1 carrinho”` | Passou | `../evidencias/carrinhos/CT-23.png` |  | Exceção |
| CT-24 | Cadastrar carrinho sem token authorization. | Usuário sem token authorization. | Headers sem o Authorization;
Produto: Mouse QA r5v8;
Quantidade: 1. | 401, **`"Token de acesso ausente, inválido, expirado ou usuário do token não existe mais"`** | 401, `"Token de acesso ausente, inválido, expirado ou usuário do token não existe mais”` | Passou | `../evidencias/carrinhos/CT-24.png` |  | Exceção |
| CT-25 | Buscar carrinho com ID válido. | ID carrinho do CT-21. | ID carrinho CT-21. | 200, Carrinho encontrado. | 200, `{
"produtos": [
{
"idProduto": "Y9dL9Z0mvVWR5w0S",
"quantidade": 3,
"precoUnitario": 150
}
],
"precoTotal": 450,
"quantidadeTotal": 3,
"idUsuario": "K1inpdzXfZrIisdi",
"_id": "i862cx3ryrP8P6qT"
}` | Passou | `../evidencias/carrinhos/CT-25.png` |  | Principal |
| CT-26 | Buscar carrinho com ID inválido. | ID inválido. | ID: Cw5Nr8Yd3Mx1Fb6J | 400,  **`"Carrinho não encontrado"`** | 400, `"Carrinho não encontrado”` | Passou | `../evidencias/carrinhos/CT-26.png` |  | Exceção |
| CT-27 | Cancelar compra como administrador. | ID do carrinho do CT-21. | CT-06; 
ID carrinho CT-21. | 200, **`"Registro excluído com sucesso"`** | 200, `"Registro excluído com sucesso. Estoque dos produtos reabastecido”` | Passou | `../evidencias/carrinhos/CT-27.png` |  | Principal |
| CT-28 | Estoque retorna após cancelamento. | CT-10. | CT-10. | Estoque retorna a 10 unidades. | 200, `{
"nome": "Mouse QA r5v8",
"preco": 150,
"descricao": "Mouse sem fio",
"quantidade": 10,
"_id": "Y9dL9Z0mvVWR5w0S"
}` | Passou | `../evidencias/produtos/CT-28.png` |  | Principal |
| CT-29 | Cancelar compra sem token authorization. | Usuário sem token authorization. | Headers sem o Authorization;
ID carrinho. | 401, **`"Token de acesso ausente, inválido, expirado ou usuário do token não existe mais"`** | 401, `"Token de acesso ausente, inválido, expirado ou usuário do token não existe mais”` | Passou | `../evidencias/carrinhos/CT-29.png` |  | Exceção |
| CT-30 | Concluir compra como administrador | CT-21 (carrinho recriado conforme CT-21, após o CT-29) | CT-21. | 200 ,**`"Registro excluído com sucesso"`** | 200,`"Registro excluído com sucesso”` | Passou | `../evidencias/carrinhos/CT-30.png` |  | Principal |
| CT-31 | Carrinho excluído após conclusão da compra. | ID do carrinho recriado. | ID do carrinho recriado. | 400, `"Carrinho não encontrado”` | 400, `"Carrinho não encontrado”` | Passou | `../evidencias/carrinhos/CT-31.png` |  | Principal |
| CT-32 | Concluir compra sem token | Usuário sem token authorization. | Headers sem o Authorization;
ID carrinho recriado. | 401, **`"Token de acesso ausente, inválido, expirado ou usuário do token não existe mais"`** | 401, `"Token de acesso ausente, inválido, expirado ou usuário do token não existe mais”` | Passou | `../evidencias/carrinhos/CT-32.png` |  | Exceção |
| CT-33 | Cadastrar produto como usuário comum. | usuário comum e dados do produto. | Token do U3; 
Nome: Produto Comum r5v8; 
Preço: 100; 
Descrição: Teste;
Quantidade 5. | 403, `"Rota exclusiva para administradores"` | 403, `"Rota exclusiva para administradores”` | Passou | `../evidencias/produtos/CT-33.png` |  | Exceção |
| CT-34 | Excluir produto como usuário comum. | usuário comum e ID produto. | Token do U3;
ID do P1. | 403, `“Rota exclusiva para administradores"` | 403, `"Rota exclusiva para administradores”` | Passou | `../evidencias/produtos/CT-34.png` |  | Exceção |
| CT-35 | Editar produto como usuário comum. | usuário comum ID produto. | Token do U3; 
ID do P1 com nome Mouse QA r5v8 alterado. | 403,  `"Rota exclusiva para administradores"`  | 403, `"Rota exclusiva para administradores”` | Passou | `../evidencias/produtos/CT-35.png` |  | Exceção |