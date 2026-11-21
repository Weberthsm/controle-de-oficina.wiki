# Índice de User Stories

## O que são User Stories?

User Stories são descrições curtas de uma funcionalidade sob a ótica de quem a usa, no formato **"Como [perfil], quero [funcionalidade], para [benefício]."**

No Controle de Oficina, as User Stories estão organizadas em **4 épicos**, da busca pela placa até a aprovação do orçamento pelo cliente. Cada US tem critérios de aceitação ligados às regras de negócio (RN), condições de teste e casos de teste.

---

## Sumário das User Stories

| Código | Título | Épico | Perfil | Resumo | Link |
|---|---|---|---|---|---|
| US01 | Cliente e Veículo pela Placa | Épico 1 — Atendimento | Atendente | Buscar o veículo pela placa ou fazer o cadastro rápido | [US01 Cliente e Veículo pela Placa](US01-Cliente-e-Veículo-pela-Placa) |
| US02 | Abertura da OS e Lançamento de Itens | Épico 1 — Atendimento | Atendente | Abrir a OS e lançar serviços, peças e desconto | [US02 Abertura da OS e Lançamento de Itens](US02-Abertura-da-OS-e-Lançamento-de-Itens) |
| US03 | Andamento da OS | Épico 2 — Andamento e Painel | Atendente | Mover a OS pelas etapas, enviar o orçamento e cancelar | [US03 Andamento da OS](US03-Andamento-da-OS) |
| US04 | Painel da Oficina | Épico 2 — Andamento e Painel | Atendente / Dono | Ver as OS em andamento por status e as encerradas | [US04 Painel da Oficina](US04-Painel-da-Oficina) |
| US05 | Aprovação do Orçamento pelo Cliente | Épico 3 — Aprovação pelo Cliente | Cliente da oficina | Aprovar ou recusar o orçamento por um link, sem login | [US05 Aprovação do Orçamento pelo Cliente](US05-Aprovação-do-Orçamento-pelo-Cliente) |
| US06 | Acesso Protegido por Token | Épico 4 — Acesso e Documentação | Atendente | Entrar com o usuário de demonstração e usar o token JWT | [US06 Acesso Protegido por Token](US06-Acesso-Protegido-por-Token) |
| US07 | Documentação da API | Épico 4 — Acesso e Documentação | Desenvolvedor / QA | Consultar e testar a API pelo Swagger | [US07 Documentação da API](US07-Documentação-da-API) |

---

## Totais por Épico

| Épico | User Stories | Condições de teste | Casos de teste |
|---|---|---|---|
| Épico 1 — Atendimento | US01, US02 | 27 | 34 |
| Épico 2 — Andamento e Painel | US03, US04 | 18 | 23 |
| Épico 3 — Aprovação pelo Cliente | US05 | 13 | 14 |
| Épico 4 — Acesso e Documentação | US06, US07 | 12 | 12 |
| **Total** | **7 USs** | **70** | **83** |

---

## Distribuição por Tipo de Teste

| Tipo | Quantidade |
|---|---|
| Positivo | 34 |
| Negativo | 28 |
| Borda | 14 |
| Permissão | 7 |
| **Total** | **83** |
