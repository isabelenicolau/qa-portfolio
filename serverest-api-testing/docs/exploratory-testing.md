# Registro de Teste Exploratório

## Sessão EXP-001

| Campo | Informação |
| --- | --- |
| Data | 03/12/2026 |
| Área | Usuários |
| Endpoint | GET /usuarios, GET /usuarios/{_id} |
| Objetivo | Investigar exposição de dados nas respostas. |
| Duração | 30–45 minutos |
| Responsável | QA |

### Hipóteses investigadas

- A API retorna informações que não deveriam ser expostas?
- A senha é retornada em texto puro?
- A consulta exige autenticação?

### Cenários explorados

| ID | Cenário | Resultado |
| --- | --- | --- |
| EXP-001-01 | Consultar listagem sem token | status 200; a resposta traz os dados dos usuários, incluindo o campo `password` em texto puro. |
| EXP-001-02 | Consultar listagem com token | status 200; a mesma exposição do campo `password`. |
| EXP-001-03 | Consultar usuário por ID sem token | status 200; a resposta traz os dados dos usuários, incluindo o campo `password` em texto puro. |
| EXP-001-04 | Consultar usuário por ID com token | status 200; a mesma exposição do campo `password`. |
| EXP-001-05 | Comparar senha enviada e retornada | a mesma senha aparece nas duas situações. |

### Descobertas

Consultas e listagens com e sem token resultam em status 200, a resposta traz os dados dos usuários, incluindo campo `password` em texto puro. 

### Defeitos identificados

Achado de segurança confirmado e registrado como BUG-001. A senha original é devolvida em texto puro nas duas rotas, com e sem token. O CT-04 foi aprovado conforme o critério que estava documentado, mas esse critério não verificava a ausência do campo `password`; por isso, a aprovação do caso não elimina o achado.

### Observações e pendências

O ServeRest é uma API educacional de prática; os dados usados nos testes são fictícios. O risco descrito é o que existiria em um sistema real.

### Conclusão

Os endpoints `GET /usuarios` e `GET /usuarios/{_id}` retornam o campo `password` com o mesmo valor da senha cadastrada, em texto puro, tanto com quanto sem token. A descoberta foi registrada como BUG-001, com quatro evidências de reprodução. O achado demonstra exposição de credenciais no retorno da API e deve ser considerado na avaliação de segurança.