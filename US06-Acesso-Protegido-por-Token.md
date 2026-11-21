# US06 — Acesso Protegido por Token

**Épico:** [Épico 4 — Acesso e Documentação](Plano-Épico-4-Acesso-e-Documentação) · **Perfil:** Atendente

## User Story

**Como** atendente da oficina,
**quero** entrar na aplicação e ter as rotas de negócio protegidas por token,
**para** que só quem tem acesso consulte e altere veículos e OS.

---

## Critérios de Aceitação

- Todas as rotas de veículos e OS exigem token JWT (`Authorization: Bearer <token>`) — RT-01
- As rotas de login, saúde, Swagger e do link do cliente não exigem token — RT-01
- Existe só o usuário de demonstração `atendente` / `oficina123`; login e gestão de usuários estão fora do escopo — RT-02
- O token vale por 8 horas
- Com a sessão expirada, a tela volta para o login e retorna à página após entrar

> As regras completas, com as mensagens e os códigos de erro, estão em [docs/REGRAS-DE-NEGOCIO.md](https://github.com/Weberthsm/controle-de-oficina/blob/main/docs/REGRAS-DE-NEGOCIO.md).

---

## Condições de Teste

| ID | Condição | Resultado Esperado | Camada |
|---:|---|---|---|
| 1 | Gerar token com o usuário de demonstração | 200 com accessToken, tipo Bearer e validade de 8 h | API |
| 2 | Recusar usuário ou senha inválidos | 401 "Usuário ou senha inválidos." | Ambas |
| 3 | Exigir usuário e senha informados | 400 "Informe o usuário." / "Informe a senha." | API |
| 4 | Exigir token nas rotas de veículos e OS | Sem token ou com token inválido/expirado: 401 | API |
| 5 | Manter abertas as rotas públicas | Login, saúde, Swagger e `/api/publico/*` respondem sem token | API |
| 6 | Redirecionar ao login as telas sem sessão | A tela abre o login e volta à página pedida após entrar | Web |
| 7 | Tratar sessão expirada durante o uso | Volta ao login com o aviso "Sua sessão expirou. Entre novamente." | Web |

---

## Casos de Teste

| TC | Título | Tipo | Camada | CTs cobertas |
|---|---|---|---|---|
| TC01 | Login com o usuário de demonstração | Positivo | Ambas | CT01 |
| TC02 | Login com senha errada | Negativo | Ambas | CT02 |
| TC03 | Login sem usuário e sem senha | Negativo | API | CT03 |
| TC04 | Chamar rotas de OS sem token, com token inválido e com token alterado | Permissão | API | CT04 |
| TC05 | Chamar saúde, Swagger e página pública sem token | Positivo | API | CT05 |
| TC06 | Abrir uma tela protegida sem estar logado | Permissão | Web | CT06 |
| TC07 | Token expirado durante o uso da tela | Borda | Web | CT07 |

---

## Endpoints Relacionados

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/api/auth/login` | Obtém o token de acesso |

**Exemplo de corpo da requisição** (`/api/auth/login`):
```json
{
  "usuario": "atendente",
  "senha": "oficina123"
}
```

---

## Automação

Não há testes automatizados nesta versão: o prompt do projeto determina **"Não crie testes automatizados"**. Os casos acima são executados manualmente ou pela IA no navegador.

Candidatos a automação numa versão futura: exigência de token em todas as rotas de negócio.
