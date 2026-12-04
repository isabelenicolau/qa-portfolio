# Plano de Teste — ServeRest API

## 1. Objetivo

Validar o comportamento funcional da API ServeRest, verificando a conformidade entre os resultados observados e o contrato documentado. 

O projeto contempla a execução manual de testes, documentação dos resultados, identificação de possíveis defeitos e preparação de uma base para futura automação com Python.

**Objetivos específicos:**

- Validar operações e regras de negócio dos endpoints selecionados.
- Verificar respostas HTTP, estrutura e tipos dos dados.
- Testar cenários válidos, inválidos, limites e campos ausentes.
- Verificar autenticação e autorização.
- Documentar divergências reproduzíveis entre o comportamento observado e o esperado.

## 2. Escopo

### 2.1 Funcionalidades contempladas

| Área | Endpoints/funcionalidades | Prioridade |
| --- | --- | --- |
| Login | POST /login | Alta |
| Usuários | POST /usuarios, GET /usuarios/{id}, DELETE/usuarios/{id} | Alta |
| Produtos | POST /produtos, GET/produtos/{id}, DELETE /produtos/{id}, PUT /produtos/{id} | Alta |
| Carrinhos | POST, GET /carrinhos/{id}, DELETE /carrinhos/concluir-compra, DELETE /carrinhos/cancelar-compra | Alta |

### 2.2 Fora do escopo

- Testes de performance, carga e estresse.
- Pentest e auditoria avançada de segurança.
- Testes de interface (UI).
- Testes E2E com Cypress.
- Compatibilidade entre navegadores.
- Integrações externas não documentadas.
- Testes de infraestrutura e recuperação de desastres.

A automação completa dos endpoints também não faz parte desta etapa. Será desenvolvida incrementalmente após a validação manual.

## 3. Estratégia de teste

### 3.1 Tipos de teste

| Tipo/Técnica | Aplicação |
| --- | --- |
| Funcional | Validar operações com dados válidos e resultados esperados. |
| Negativo | Testar credenciais incorretas, campos ausentes e dados inválidos. |
| Valores limite | Verificar limites documentados para campos e parâmetros. |
| Regras de negócio | Validar estoque, carrinhos, compras e operações relacionadas. |
| Contrato | Conferir status HTTP, estrutura, campos e tipos das respostas. |
| Particionamento de equivalência | Separar dados válidos e inválidos em classes de equivalência. |
| Análise de valores limite | Verificar valores mínimos, máximos e adjacentes, quando documentados. |

### **3.2 Autenticação e autorização**

Verificar o comportamento das rotas conforme os níveis de acesso previstos na documentação:

- Requisição sem token.
- Requisição com usuário autenticado.
- Requisição com perfil administrador.

### 3.3 Ordem de execução

A execução seguirá as dependências entre funcionalidades:

1. **Login:** autenticação e obtenção do token.
2. **Usuários:** cadastro, consulta e exclusão.
3. **Produtos:** cadastro, consulta, edição e exclusão.
4. **Carrinhos:** criação, consulta, conclusão e cancelamento de compras.

A prioridade será definida considerando o impacto funcional e os riscos identificados.

## 4. Ambiente e ferramentas

| Item | Configuração |
| --- | --- |
| API | ServeRest |
| Ambiente | Online |
| URL base | [https://serverest.dev](https://serverest.dev) |
| Documentação | Swagger |
| Execução manual | Postman |
| Sistema operacional | Windows 11 |
| Automação futura | Python |

**Cuidados**

- Utilizar dados fictícios e e-mails únicos.
- Não executar sequências desnecessárias de requisições.
- Não realizar testes de carga no ambiente público.
- Não publicar tokens, senhas ou dados sensíveis.
- Considerar a validade do token e renová-lo quando necessário.
- Em respostas HTTP 429, interromper as requisições e respeitar o intervalo indicado em `Retry-After`, quando disponível.

## 5. Critérios de entrada

A execução poderá começar quando:

- [ ]  Plano de teste revisado.
- [ ]  Documentação e endpoints acessíveis.
- [ ]  Casos de teste documentados com resultado esperados.
- [ ]  Postman configurado com a URL base.
- [ ]  Dados e pré-condições preparados.
- [ ]  Ambiente disponível para execução.

## 6. Critérios de saída

A etapa de testes manuais será considerada concluída quando:

- [ ]  Todos os casos planejados estiverem executados ou justificados como bloqueados.
- [ ]  Resultados e status das execuções estiverem registrados.
- [ ]  Evidências estiverem armazenadas e sanitizadas.
- [ ]  Defeitos reproduzíveis estiverem documentados.
- [ ]  Limitações e riscos residuais estiverem registrados.
- [ ]  Relatório final estiver elaborado.

## 7. Riscos e limitações

| Risco | Impacto | Mitigação |
| --- | --- | --- |
| Indisponibilidade da API | Interrupção dos testes. | Registrar a indisponibilidade e utilizar ambiente local, se necessário. |
| Limite de requisições (429) | Bloqueio temporário. | Controlar frequência e respeitar Retry-After. |
| Alteração da documentação | Casos podem ficar desatualizados | Registrar a referência utilizada e revisar expectativas. |
| Dados compartilhados ou removidos | Falha de repetibilidade. | Utilizar dados próprios e verificar pré-condições. |
| Falha na limpeza | Resíduos e conflitos entre testes. | Registrar IDs e realizar limpeza controlada. |
| Expiração do token | Falhas de autenticação em operações protegidas. | Renovar o token e distinguir expiração de defeito. |
| Instabilidade de rede | Resultados inconclusivos. | Registrar horário e repetir somente quando justificável. |

## **7.1 Cenários prioritários de risco**

| Risco | Impacto | Prioridade |
| --- | --- | --- |
| Login aceitar credenciais incorretas. | Alto | Alta |
| Cadastro aceitar campos obrigatórios vazios. | Alto | Alta |
| Cadastro permitir e-mails duplicados. | Médio | Médio |
| Usuário sem token executar operações exclusivas de administrador. | Alto | Alta |
| Usuário sem token cadastrar produtos | Alto | Alta |
| Usuário sem token cadastrar carrinhos, caso não permitido pelo contrato. | Alto | Alta |
| Conclusão de compra não atualizar corretamente o carrinho. | Alto | Alta |
| Cancelamento não restaurar o estoque dos produtos. | Alto | Alta |

## 8. Registro de defeitos e evidências

Um defeito deverá ser registrado após a confirmação e reprodução da divergência entre o resultado esperado e o obtido.

**Informações obrigatórias:**

- ID do caso de teste relacionado.
- Endpoint e método HTTP.
- Ambiente de execução.
- Pré-condições e passos para reprodução.
- Resultado esperado e resultado obtido.
- Status HTTP.
- Evidência.
- Severidade sugerida.

**Organização das evidências:**

`/evidencias/<area>/`

Os arquivos deverão utilizar o ID do caso de teste como referência no nome.

Tokens, senhas e dados pessoais deverão ser removidos ou mascarados antes da publicação.

## 9. Entregáveis

- [x]  Plano de teste revisado.
- [x]  Casos de teste documentados.
- [x]  Coleção Postman e ambiente sem credenciais.
- [x]  Registros de execução manual
- [x]  Evidências dos testes.
- [x]  Registro de sessão exploratória.
- [x]  Relatório de defeitos.
- [x]  Relatório final.
- [x]  README e publicação no GitHub.

**Observação:** O comportamento da API será avaliado considerando a versão da documentação consultada durante a execução. Resultados poderão variar em função de alterações no ambiente público e dos dados compartilhados.