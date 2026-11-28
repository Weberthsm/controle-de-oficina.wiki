# Plano e Estratégia de Testes — Épico 4: Acesso e Documentação da API

**User Stories:** [US06](US06-Acesso-Protegido-por-Token) (Acesso Protegido por Token), [US07](US07-Documentação-da-API) (Documentação da API)

---

## 1. Épico e Estimativa Geral de Esforço em Testes

### Descrição do Épico

O Épico 4 cobre o acesso protegido por token JWT e a documentação da API no Swagger. Login e gestão de usuários estão fora do escopo do produto: existe um único usuário de demonstração, usado para obter o token. O foco é garantir que nenhuma rota de negócio fique aberta sem token e que a documentação permita testar a API.

### Estimativa de Esforço

| Épico | Esforço |
|---|---|
| Acesso e Documentação | Baixo |

---

## 2. User Stories e Estimativa de Esforço em Testes

| Código | Descrição | Esforço |
|---|---|---|
| US06 | Acesso Protegido por Token | Baixo |
| US07 | Documentação da API | Baixo |

---

## 3. Condições de Teste e Camadas

### US06 — Acesso Protegido por Token

| ID | Condição | Resultado Esperado | Camada |
|---:|---|---|---|
| 1 | Gerar token com o usuário de demonstração | 200 com accessToken, tipo Bearer e validade de 8 h | API |
| 2 | Recusar usuário ou senha inválidos | 401 "Usuário ou senha inválidos." | Ambas |
| 3 | Exigir usuário e senha informados | 400 "Informe o usuário." / "Informe a senha." | API |
| 4 | Exigir token nas rotas de veículos e OS | Sem token ou com token inválido/expirado: 401 | API |
| 5 | Manter abertas as rotas públicas | Login, saúde, Swagger e `/api/publico/*` respondem sem token | API |
| 6 | Redirecionar ao login as telas sem sessão | A tela abre o login e volta à página pedida após entrar | Web |
| 7 | Tratar sessão expirada durante o uso | Volta ao login com o aviso "Sua sessão expirou. Entre novamente." | Web |

### US07 — Documentação da API

| ID | Condição | Resultado Esperado | Camada |
|---:|---|---|---|
| 1 | Disponibilizar o Swagger sem token | Página do Swagger abre em `/api/docs` | API |
| 2 | Disponibilizar a especificação OpenAPI 3 | JSON com `openapi: 3.x` e todas as rotas | API |
| 3 | Permitir chamar rotas protegidas após o Authorize | Rotas de veículos e OS respondem 200 com o token informado | API |
| 4 | Documentar as respostas de erro no formato padrão | Cada rota lista seus códigos de erro com o esquema ErroRespostaDto | API |
| 5 | Responder a verificação de saúde sem token | `GET /api/health` responde `{ status: "ok" }` | API |

---

## 4. Missões de Teste Exploratório

**Explore** as rotas protegidas e públicas
**Com** chamadas sem token, com token inválido, alterado e expirado
**Para** descobrir rotas de negócio acessíveis sem autenticação

---

## 5. Testes Não Funcionais

| Tipo | Teste | Resultado Esperado |
|---|---|---|
| **Segurança** | Rotas de veículos e OS sem token | Todas respondem 401, inclusive com token alterado |
| **Segurança** | Comparação de usuário e senha | Mensagem única "Usuário ou senha inválidos." para usuário ou senha errados |
| **Documentação** | Especificação OpenAPI | Documento OpenAPI 3 válido com todas as rotas e respostas de erro |

---

## 6. Automação de Testes

Testes automatizados com **Playwright + TypeScript** (camadas de API e tela), na pasta [`tests/`](https://github.com/Weberthsm/controle-de-oficina/tree/main/tests) do repositório, rodando no GitHub Actions em todo pull request para a `main`.

| User Story | Situação | Camadas | Testes | Casos cobertos |
|---|---|---|---|---|
| [US06](US06-Acesso-Protegido-por-Token) | Pendente — candidatos: exigência de token em todas as rotas de negócio | — | — | — |
| [US07](US07-Documentação-da-API) | Pendente — candidatos: validação da especificação OpenAPI | — | — | — |

Arquivos, cobertura por caso de teste e comandos estão na seção **Automação** de cada User Story.

---

## 7. Mapeamento dos Dados de Teste

| Dado | Tipo | Responsável | Status |
|---|---|---|---|
| Usuário de demonstração atendente / oficina123 | Configuração (USUARIO_DEMO / SENHA_DEMO) | QA | Criado |
| Token inválido (ex.: abc.def.ghi) | Valor estático de teste | QA | Criado |

> Os dados de teste são recriados a cada início da API (banco em memória). Lista completa no [README](https://github.com/Weberthsm/controle-de-oficina#dados-de-teste-inclu%C3%ADdos).

---

## 8. Defeitos Conhecidos

| ID | Defeito | Camada |
|---|---|---|
| 001 | O token fica guardado no armazenamento do navegador (localStorage); não há revogação nem logout no servidor | Web |
| 002 | O segredo do JWT tem um valor padrão de desenvolvimento quando JWT_SECRET não é definido | API |
