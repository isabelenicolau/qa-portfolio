# Massa de dados
| Dado | Valores | Usado em |
| --- | --- | --- |
| Admin (A1) | Nome: Adm QA r5v8; <br> E-mail: [adm.r5v8@qa.com.br](mailto:adm.r5v8@qa.com.br); <br> Senha: Adm@2026; <br> Administrador: True. | CT-01, 04, 06, 07; token de admin nos demais <br> BUG-001 |
| E-mail repetido | Nome: Duplicado r5v8; <br> E-mail: [adm.r5v8@qa.com.br](mailto:adm.r5v8@qa.com.br); <br> Senha: Dup@2026; <br> Administrador: False. | CT-02 |
| Cadastro inválido | Nome: vazio; <br> E-mail: [comum.r5v8qa.com.br](http://comum.r5v8qa.com.br/); <br> Senha: vazio; <br> Administrador: True. | CT-03 |
| ID de usuário inexistente | Zx9Kp2Lm4Qw7Rt1V | CT-05 |
| Senha incorreta | E-mail: [adm.r5v8@qa.com.br](mailto:adm.r5v8@qa.com.br); <br> Senha: Errada@99 | CT-07 |
| Usuário a excluir, sem carrinho (U2) | Nome: Excluir Sem Carrinho r5v8; <br> E-mail: [excluir.r5v8@qa.com.br](mailto:excluir.r5v8@qa.com.br); <br> Senha: Excl@2026; <br> Administrador: false. | CT-08 |
| Produto P2 | Nome: Teclado QA r5v8; <br> Preço: 200; <br> Descrição: Teclado ABNT2; <br> Quantidade: 5. | CT-09, 15, 17, 18 |
| Usuário com carrinho (U3) | Nome: Comum Com Carrinho r5v8; <br> E-mail: [carrinho.r5v8@qa.com.br](mailto:carrinho.r5v8@qa.com.br); <br> Senha: Carr@2026; <br> Administrador: false; <br> Carrinho com 1 unidade de P2 (Teclado QA r5v8) | CT-09, 15 |
| Usuário comum (U4) | Nome: Comum Alvo r5v8; <br> E-mail: [comum.r5v8@qa.com.br](mailto:comum.r5v8@qa.com.br); Senha: Comum@26; <br> Administrador: false. | 33, 34, 35 |
| Produto P1 | Nome: Mouse QA r5v8; <br> Preço: 150; <br> Descrição: Mouse sem fio; <br> Quantidade: 10. | CT-10, 12, 13, 17, 18, 20; carrinhos CT-21 a CT-30 |
| Produto sem token | Nome: Produto Sem Token r5v8; <br> Preço: 100; <br> Descrição: Teste; <br> Quantidade: 5. | CT-11 (não deve ser criado) |
| ID de produto inexistente | Qa9Wm3Xr7Tz2Ld5N | CT-14 |
| Produto P3 (fora de carrinho) | Nome: Produto Excluir r5v8; <br> Preço: 80; <br> Descrição: Teste de exclusão; Quantidade: 5. | CT-16 |
| Edição com nome existente | Nome: Teclado QA r5v8; <br> Preço: 150; <br> Descrição: Mouse sem fio; <br> Quantidade: 10. | CT-18 |
| PUT com ID inexistente | ID: Hn4Vb8Zc2Xk6Pq9S; <br> Nome: Produto Via PUT r5v8; <br> Preço: 60; <br> Descrição: Criado pelo PUT; <br> Quantidade: 3. | CT-19 (cria produto, apagar na limpeza) |
| Edição sem token | Nome: Mouse QA r5v8 editado; <br> Preço: 160; <br> Descrição: Mouse sem fio; <br> Quantidade: 10. | CT-20 |
| Carrinho 1 (A1) | 3 unidades de P1 | CT-21, 22, 25, 27, 28; no CT-23 tente um segundo carrinho (1 unidade de P1); no CT-24, o mesmo sem token |
| ID de carrinho inválido | Cw5Nr8Yd3Mx1Fb6J | CT-26 |
| Carrinho 2 (A1) | 3 unidades de P1 | CT-30 e CT-31 |
| UTS | Nome: Usuario Teste Senha <br> E-mail: testesenha@qa.com.br <br> Senha: teste123 <br> Administrador: false | BUG-001 |
