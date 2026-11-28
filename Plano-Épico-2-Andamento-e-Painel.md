# Plano e Estratégia de Testes — Épico 2: Andamento da OS e Painel da Oficina

**User Stories:** [US03](US03-Andamento-da-OS) (Andamento da OS), [US04](US04-Painel-da-Oficina) (Painel da Oficina)

---

## 1. Épico e Estimativa Geral de Esforço em Testes

### Descrição do Épico

O Épico 2 cobre o fluxo de status da OS (Aberta → Aguardando aprovação → Em execução → Pronta → Entregue, além do cancelamento) e o painel que mostra a operação da oficina numa única tela. O risco principal está nas transições: uma OS finalizada não pode voltar a ser alterada e o orçamento enviado ao cliente não pode mudar.

### Estimativa de Esforço

| Épico | Esforço |
|---|---|
| Andamento e Painel | Médio |

---

## 2. User Stories e Estimativa de Esforço em Testes

| Código | Descrição | Esforço |
|---|---|---|
| US03 | Andamento da OS | Médio |
| US04 | Painel da Oficina | Médio |

---

## 3. Condições de Teste e Camadas

### US03 — Andamento da OS

| ID | Condição | Resultado Esperado | Camada |
|---:|---|---|---|
| 1 | Seguir o fluxo de status na sequência, sem pular etapas | Mudança fora do fluxo recusada: 422 "Não é possível passar de "&lt;atual&gt;" para "&lt;novo&gt;"." | API |
| 2 | Exigir ao menos um item para enviar para aprovação | OS continua Aberta: 422 "Inclua ao menos um item antes de enviar para aprovação." | Ambas |
| 3 | Aprovar (Em execução) ou devolver para Aberta a partir de Aguardando aprovação | Status muda conforme a ação e os itens voltam a ser editáveis na devolução | Ambas |
| 4 | Gerar o link do WhatsApp só em Aguardando aprovação, com o conteúdo completo | Link `https://wa.me/55<telefone>?text=…` com OS, placa, modelo, itens, total e link de aprovação; fora do status: 422 | Ambas |
| 5 | Permitir cancelar a partir de Aberta, Aguardando aprovação, Em execução e Pronta | OS passa para Cancelada | API |
| 6 | Exigir motivo no cancelamento | Não cancelar: "Informe o motivo do cancelamento." | Ambas |
| 7 | Impedir qualquer alteração em OS Entregue ou Cancelada | Não alterar: 422 "A OS nº &lt;n&gt; está &lt;status&gt; e não pode mais ser alterada." | Ambas |
| 8 | Registrar cada mudança no histórico com data/hora, motivo e origem | Histórico na ordem, com motivo no cancelamento e origem (atendente ou cliente) | Ambas |
| 9 | Pedir confirmação antes da entrega | Desistir mantém a OS como Pronta | Web |
| 10 | Impedir que duas mudanças simultâneas sobrescrevam uma à outra | A segunda recebe 409 "A OS foi alterada por outra pessoa. Recarregue a página." | API |

### US04 — Painel da Oficina

| ID | Condição | Resultado Esperado | Camada |
|---:|---|---|---|
| 1 | Exibir as quatro colunas em andamento com a contagem correta | Aberta, Aguardando aprovação, Em execução e Pronta com a quantidade de OS | Web |
| 2 | Exibir no cartão número, placa, modelo, cliente, total e tempo no status | Todas as informações presentes no cartão | Web |
| 3 | Ordenar cada coluna das OS mais antigas para as mais recentes | A OS aberta há mais tempo aparece no topo | Ambas |
| 4 | Retirar do quadro as OS Entregues e Canceladas | A OS aparece em Encerradas, das mais recentes para as mais antigas | Ambas |
| 5 | Buscar encerradas por placa, inclusive parte da placa | Lista filtrada; sem resultado mostra "Nenhuma OS encerrada para esta placa." | Ambas |
| 6 | Avançar o status pelo cartão respeitando as mesmas regras | Sem itens não envia; entrega pede confirmação | Web |
| 7 | Sinalizar no cartão a resposta dada pelo cliente no link | Etiqueta "Aprovado pelo cliente" ou "Recusado pelo cliente" | Web |
| 8 | Atualizar o painel automaticamente | Contagens e tempos atualizados a cada 30 segundos sem recarregar | Web |

---

## 4. Missões de Teste Exploratório

**Explore** as mudanças de status com idas e voltas
**Com** devolver, reenviar, aprovar e cancelar em cada etapa, pela tela e pela API
**Para** descobrir transições não previstas ou OS finalizadas que ainda aceitam alteração

---

**Explore** o painel com muitas OS
**Com** dezenas de OS em cada coluna e duas abas abertas ao mesmo tempo
**Para** descobrir contagens erradas, ordenação incorreta ou cartões desatualizados

---

## 5. Testes Não Funcionais

| Tipo | Teste | Resultado Esperado |
|---|---|---|
| **Concorrência** | Duas pessoas mudando o status da mesma OS ao mesmo tempo | Apenas uma mudança é gravada; a outra recebe 409 "A OS foi alterada por outra pessoa" |
| **Usabilidade** | Painel no celular e no computador | Colunas empilhadas no celular e lado a lado no computador, sem rolagem horizontal |
| **Performance** | Carregamento do painel | Resposta da API em até 700 ms em condições normais de uso |

---

## 6. Automação de Testes

Testes automatizados com **Playwright + TypeScript** (camadas de API e tela), na pasta [`tests/`](https://github.com/Weberthsm/controle-de-oficina/tree/main/tests) do repositório, rodando no GitHub Actions em todo pull request para a `main`.

| User Story | Situação | Camadas | Testes | Casos cobertos |
|---|---|---|---|---|
| [US03](US03-Andamento-da-OS) | Pendente — candidatos: transições de status permitidas e proibidas, conteúdo da mensagem do WhatsApp | — | — | — |
| [US04](US04-Painel-da-Oficina) | Pendente — candidatos: contagem e ordenação das colunas, busca nas encerradas | — | — | — |

Arquivos, cobertura por caso de teste e comandos estão na seção **Automação** de cada User Story.

---

## 7. Mapeamento dos Dados de Teste

| Dado | Tipo | Responsável | Status |
|---|---|---|---|
| Uma OS em cada status (seed: Aberta, Aguardando, Em execução, Pronta, Entregue, Cancelada) | Massa de teste (seed) | QA | Criado |
| OS encerradas para busca (ABC1234 e RIO7B34) | Massa de teste (seed) | QA | Criado |
| Motivo de cancelamento | Valor estático de teste | QA | Criado |
| Muitas OS por coluna | Massa de teste (gerada em teste) | QA | Criado sob demanda |

> Os dados de teste são recriados a cada início da API (banco em memória). Lista completa no [README](https://github.com/Weberthsm/controle-de-oficina#dados-de-teste-inclu%C3%ADdos).

---

## 8. Defeitos Conhecidos

| ID | Defeito | Camada |
|---|---|---|
| 001 | "Mais antigas primeiro" usa a data de abertura, não o tempo no status atual (dúvida de regra em aberto) | Web |
| 002 | O envio pelo WhatsApp não fica registrado no histórico da OS | API |
| 003 | Devolver o orçamento para Aberta não pede motivo | API |
