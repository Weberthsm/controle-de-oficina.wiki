# US07 — Documentação da API

**Épico:** [Épico 4 — Acesso e Documentação](Plano-Épico-4-Acesso-e-Documentação) · **Perfil:** Desenvolvedor / QA

## User Story

**Como** desenvolvedor ou QA,
**quero** consultar a documentação interativa da API,
**para** entender as rotas, os dados aceitos e as respostas de erro, e testá-las sem outra ferramenta.

---

## Critérios de Aceitação

- A documentação Swagger fica disponível em `/api/docs`, sem token
- A especificação OpenAPI 3 fica disponível em `/api/docs-json`
- O botão Authorize aceita o token Bearer e permite chamar as rotas protegidas
- Cada rota documenta as respostas de erro no formato padrão `{ statusCode, error, message, erros? }`
- A rota de saúde responde sem token

> As regras completas, com as mensagens e os códigos de erro, estão em [docs/REGRAS-DE-NEGOCIO.md](https://github.com/Weberthsm/controle-de-oficina/blob/main/docs/REGRAS-DE-NEGOCIO.md).

---

## Condições de Teste

| ID | Condição | Resultado Esperado | Camada |
|---:|---|---|---|
| 1 | Disponibilizar o Swagger sem token | Página do Swagger abre em `/api/docs` | API |
| 2 | Disponibilizar a especificação OpenAPI 3 | JSON com `openapi: 3.x` e todas as rotas | API |
| 3 | Permitir chamar rotas protegidas após o Authorize | Rotas de veículos e OS respondem 200 com o token informado | API |
| 4 | Documentar as respostas de erro no formato padrão | Cada rota lista seus códigos de erro com o esquema ErroRespostaDto | API |
| 5 | Responder a verificação de saúde sem token | `GET /api/health` responde `{ status: "ok" }` | API |

---

## Casos de Teste

| TC | Título | Tipo | Camada | CTs cobertas |
|---|---|---|---|---|
| TC01 | Abrir o Swagger e localizar as rotas por grupo | Positivo | API | CT01 |
| TC02 | Baixar a especificação OpenAPI e conferir a versão | Positivo | API | CT02 |
| TC03 | Login pelo Swagger, Authorize e chamada protegida | Positivo | API | CT03 |
| TC04 | Conferir códigos de erro documentados nas rotas de OS | Positivo | API | CT04 |
| TC05 | Verificação de saúde sem token | Positivo | API | CT05 |

---

## Endpoints Relacionados

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/api/docs` | Documentação Swagger |
| GET | `/api/docs-json` | Especificação OpenAPI 3 (JSON) |
| GET | `/api/health` | Saúde da API |

---

## Automação

Não há testes automatizados nesta versão: o prompt do projeto determina **"Não crie testes automatizados"**. Os casos acima são executados manualmente ou pela IA no navegador.

Candidatos a automação numa versão futura: validação da especificação OpenAPI.
