# Relatório de Execução de Testes — ServeRest API

**Versão:** 1.0

**Projeto:** QA 1 — ServeRest API Testing

**Sistema:** ServeRest — API REST de loja virtual

**Ambiente:** Online

**URL base:** [https://serverest.dev](https://serverest.dev/)

**Ferramenta:** Postman

**Período de execução:** 02/12/2026 a 03/12/2026

**Status:** Execução concluída

---

## 1. Objetivo

Registrar os resultados da execução dos testes funcionais manuais realizados na API ServeRest, avaliando o comportamento dos endpoints selecionados em relação à documentação e aos resultados esperados definidos nos casos de teste.

## 2. Resumo da execução

Foram planejados e executados 35 casos de teste, distribuídos entre as funcionalidades de autenticação, usuários, produtos e carrinhos.

| Indicador | Resultado |
| --- | --- |
| Casos planejados | 35 |
| Casos executados | 35 |
| Aprovados (Pass) | 35 |
| Reprovados (Fail) | 0 |
| Bloqueados (Blocked) | 0 |
| Não executados (Not Run) | 0 |
| Taxa de aprovação | 100% |

Todos os casos executados apresentaram resultados compatíveis com os resultados esperados definidos.

## 3. Período de execução

A execução foi distribuída em dois dias:

- **02/12/2026:** execução dos casos CT-01 a CT-09.
- **03/12/2026:** execução dos casos CT-10 a CT-35.

## 4. Cobertura funcional

Foram contempladas as seguintes áreas:

| Área | Funcionalidades |
| --- | --- |
| Login | Autenticação e validação de credenciais. |
| Usuários | Cadastro, consulta e exclusão. |
| Produtos | Cadastro, consulta, edição e exclusão. |
| Carrinhos | Criação, consulta, conclusão e cancelamento de compras. |

A cobertura desta versão está limitada aos cenários descritos nos 35 casos de teste executados.

## 5. Descobertas exploratórias e observações

Durante a exploração da API e a execução dos testes, foram observados comportamentos que merecem investigação ou esclarecimento.

| ID | Observação | Classificação inicial |
| --- | --- | --- |
| EXP-01 / BUG-001 | `GET /usuarios` e `GET /usuarios/{_id}` retornam a senha original em texto puro, com e sem token. | Falha de segurança confirmada — exposição de credenciais |
| EXP-02 | Operações DELETE retornam HTTP 200 mesmo quando nenhum registro é excluído. | Comportamento a investigar |
| EXP-03 | Consulta de usuário inexistente retorna HTTP 400 em vez de 404. | Divergência de convenção HTTP |

**BUG-001 — achado confirmado:** a comparação entre o valor enviado no cadastro e o valor retornado confirmou que a API expõe a senha original em texto puro. A exposição ocorre tanto em `GET /usuarios` quanto em `GET /usuarios/{_id}`, com e sem token. O defeito está documentado no relatório BUG-001, com quatro evidências.

Os 35 casos continuam registrados como aprovados porque foram executados conforme os resultados esperados documentados naquela versão. Entretanto, o critério do CT-04 não verificava a ausência do campo `password`; essa lacuna deve ser corrigida em uma revisão dos casos de teste. A aprovação dos casos não significa que a API esteja livre de problemas de segurança.

## 6. Limitações

- Utilização de ambiente público e compartilhado.
- Possibilidade de remoção ou alteração dos dados de teste.
- Validade limitada dos tokens de autenticação.
- Possibilidade de limitação temporária de requisições.
- Comportamentos não especificados que exigem investigação adicional.

## 7. Conclusão

A primeira rodada de testes funcionais manuais da API ServeRest foi concluída com 35 casos executados e 100% de aprovação segundo os critérios de aceitação documentados para essa rodada.

Durante a exploração, foi confirmado o BUG-001: os endpoints `GET /usuarios` e `GET /usuarios/{_id}` retornam a senha original em texto puro, com e sem token. Esse achado não foi contabilizado como caso reprovado porque surgiu na investigação exploratória e o critério documentado do CT-04 não verificava a ausência do campo `password`. Essa lacuna deverá ser corrigida na próxima revisão dos casos.

Os resultados indicam que os cenários funcionais selecionados passaram conforme os critérios registrados, mas não permitem concluir que a API esteja livre de defeitos ou riscos de segurança. As demais observações exploratórias permanecem documentadas para acompanhamento.

A etapa manual será encerrada na versão 1.0, com o BUG-001 registrado e as oportunidades de melhoria preservadas para a próxima iteração.

## 8. Próximas etapas

- Finalizar a investigação das observações exploratórias.
- Consolidar evidências e documentação no GitHub.
- Preparar a coleção Postman para reutilização.
- Iniciar automação dos testes de API com Python e pytest.
- Desenvolver integração contínua com GitHub Actions.
- Expandir a cobertura de testes em versões futuras.

---

**Resultado da etapa:** Concluída

**Versão do relatório:** 1.0