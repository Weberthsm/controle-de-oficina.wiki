# US04 — Painel da Oficina

**Épico:** [Épico 2 — Andamento e Painel](Plano-Épico-2-Andamento-e-Painel) · **Perfil:** Atendente / Dono

## User Story

**Como** atendente ou dono da oficina,
**quero** ver todas as OS em andamento agrupadas por status numa única tela,
**para** saber o que está parado e o que precisa de ação sem procurar OS por OS.

---

## Critérios de Aceitação

- Uma coluna para cada status em andamento, com a quantidade de OS — RN-04.1
- Cada cartão mostra número da OS, placa, modelo, cliente, total e tempo no status — RN-04.2
- Em cada coluna, as OS mais antigas aparecem primeiro — RN-04.3
- OS Entregues e Canceladas saem do quadro e vão para a lista de encerradas — RN-04.4
- A lista de encerradas tem busca por placa (aceita parte da placa) — RN-04.5
- O status pode ser avançado pelo cartão, com as mesmas regras do detalhe — RN-04.6
- O cartão mostra "Aprovado pelo cliente" ou "Recusado pelo cliente" — RN-04.7

> As regras completas, com as mensagens e os códigos de erro, estão em [docs/REGRAS-DE-NEGOCIO.md](https://github.com/Weberthsm/controle-de-oficina/blob/main/docs/REGRAS-DE-NEGOCIO.md).

---

## Condições de Teste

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

## Casos de Teste

| TC | Título | Tipo | Camada | CTs cobertas |
|---|---|---|---|---|
| TC01 | Colunas e contadores com uma OS em cada status | Positivo | Web | CT01 |
| TC02 | Conteúdo do cartão da OS | Positivo | Web | CT02 |
| TC03 | Ordem dos cartões pela data de abertura | Borda | Ambas | CT03 |
| TC04 | OS entregue e OS cancelada saem do quadro | Positivo | Ambas | CT04 |
| TC05 | Busca nas encerradas (vazia, exata, com hífen, parcial e sem resultado) | Positivo | Ambas | CT05 |
| TC06 | Avançar pelo cartão até Pronta | Positivo | Web | CT06 |
| TC07 | Avançar pelo cartão uma OS sem itens | Negativo | Web | CT06 |
| TC08 | Etiquetas de aprovação e recusa pelo cliente | Positivo | Web | CT07 |
| TC09 | Tempo no status atualiza sozinho | Borda | Web | CT08 |
| TC10 | Listar OS sem token | Permissão | API | CT01 |

---

## Endpoints Relacionados

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/api/ordens?situacao=andamento` | OS em andamento (mais antigas primeiro) |
| GET | `/api/ordens?situacao=encerradas&buscaPlaca={parte}` | OS encerradas com busca por placa |
| PATCH | `/api/ordens/{numero}/status` | Avanço de status pelo cartão |

---

## Automação

Não há testes automatizados nesta versão: o prompt do projeto determina **"Não crie testes automatizados"**. Os casos acima são executados manualmente ou pela IA no navegador.

Candidatos a automação numa versão futura: contagem e ordenação das colunas, busca nas encerradas.
