# Controle de Oficina — Ordens de Serviço

O **Controle de Oficina** é uma aplicação web para oficinas mecânicas registrarem as **Ordens de Serviço (OS)** dos veículos atendidos e acompanharem cada OS desde a chegada do veículo até a entrega ao cliente. É composta por uma API **NestJS** e uma SPA **Vue 3**, com tema escuro em tons de laranja e funcionamento no computador e no celular.

Projeto de portfólio pessoal. Código em [Weberthsm/controle-de-oficina](https://github.com/Weberthsm/controle-de-oficina).

---

## Stack Tecnológica

### Backend (`api/`)
| Tecnologia | Uso |
|---|---|
| NestJS 11 + TypeScript | Framework da API, organizada em módulos por domínio |
| MongoDB em memória (mongodb-memory-server + Mongoose) | Banco recriado a cada início, com dados de teste |
| JWT (via middleware) | Proteção das rotas de veículos e OS |
| class-validator | Validação dos dados recebidos |
| Swagger / OpenAPI 3 | Documentação interativa |
| @nestjs/throttler | Limite de tentativas na página pública do cliente |

### Frontend (`web/`)
| Tecnologia | Uso |
|---|---|
| Vue 3 (Composition API, `<script setup>`) | Framework reativo |
| Vite + TypeScript | Build e servidor de desenvolvimento |
| Tailwind CSS 4 | Estilização |
| Vue Router | Rotas e proteção das telas |
| Pinia | Estado (sessão e avisos) |
| Axios (com interceptors) | Chamadas à API, token e sessão expirada |

### Testes
Não há testes automatizados nesta versão, por regra do prompt do projeto. Os planos de teste por épico estão nesta wiki.

---

## Como Executar Localmente

Pré-requisito: **Node.js 20 ou superior**.

```bash
# Instalar as dependências da raiz, da API e do front-end
npm run instalar

# Subir API e front-end juntos
npm run dev
```

A API sobe em `http://localhost:3000/api` e o front-end em `http://localhost:5173`. Na primeira instalação, o mongodb-memory-server baixa o binário do MongoDB (cerca de 100 MB).

> O banco é **em memória**: sempre que a API reinicia, os dados voltam ao estado inicial.

---

## Usuário e Dados de Teste (Seed)

| Perfil | Usuário | Senha |
|---|---|---|
| Atendente (demonstração) | atendente | oficina123 |

| OS | Placa | Status | Útil para testar |
|---|---|---|---|
| 1 | ABC1234 | Entregue | OS encerrada e histórico do veículo |
| 2 | RIO7B34 | Cancelada | Motivo do cancelamento; link de aprovação invalidado |
| 3 | QWE4R56 | Em execução | Bloqueio de itens; etiqueta "Aprovado pelo cliente" |
| 4 | MNO5678 | Pronta | Entrega com confirmação |
| 5 | BRA2E19 | Aguardando aprovação | WhatsApp e link de aprovação do cliente |
| 6 | ABC1234 | Aberta (sem itens) | Envio sem itens bloqueado; km mínimo 45.200 |

A placa **KLM3N45** não tem OS (para abrir uma do zero). Para o cadastro rápido, use uma placa fora da lista, como **XYZ0A00**.

---

## Regras de Negócio Principais

- **Placa:** formato antigo (ABC1234 ou ABC-1234) ou Mercosul (ABC1D23), gravada em maiúsculas e sem hífen; não pode repetir
- **Abertura da OS:** km obrigatório e nunca menor que o da última OS; uma OS em andamento por veículo
- **Itens:** quantidade inteira maior que zero; valor maior que zero com até 2 casas; desconto de 0% a 10%
- **Fluxo:** Aberta → Aguardando aprovação → Em execução → Pronta → Entregue; cancelamento com motivo obrigatório
- **Status finais:** Entregue e Cancelada não podem mais ser alterados
- **Aprovação pelo cliente:** link público válido por 7 dias, respondido uma única vez, com dados pessoais mascarados

Lista completa em [docs/REGRAS-DE-NEGOCIO.md](https://github.com/Weberthsm/controle-de-oficina/blob/main/docs/REGRAS-DE-NEGOCIO.md) e, no código, em [api/src/common/regras-negocio.ts](https://github.com/Weberthsm/controle-de-oficina/blob/main/api/src/common/regras-negocio.ts).

---

## Links Rápidos

| Recurso | Acesso |
|---|---|
| Aplicação | `http://localhost:5173` |
| API | `http://localhost:3000/api` |
| Documentação Swagger | `http://localhost:3000/api/docs` |
| Especificação OpenAPI (JSON) | `http://localhost:3000/api/docs-json` |
| Página do cliente | `http://localhost:5173/orcamento/<código>` (link exibido na OS em Aguardando aprovação) |
| Repositório GitHub | [Weberthsm/controle-de-oficina](https://github.com/Weberthsm/controle-de-oficina) |

---

## Navegação da Wiki

| Seção | Descrição |
|---|---|
| [User Stories](Índice-de-User-Stories) | Índice das 7 User Stories, com totais de condições e casos de teste |
| [Plano Épico 1 — Atendimento](Plano-Épico-1-Atendimento) | US01, US02 |
| [Plano Épico 2 — Andamento e Painel](Plano-Épico-2-Andamento-e-Painel) | US03, US04 |
| [Plano Épico 3 — Aprovação pelo Cliente](Plano-Épico-3-Aprovação-pelo-Cliente) | US05 |
| [Plano Épico 4 — Acesso e Documentação](Plano-Épico-4-Acesso-e-Documentação) | US06, US07 |
