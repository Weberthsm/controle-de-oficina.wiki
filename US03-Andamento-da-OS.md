# US03 — Andamento da OS

**Épico:** [Épico 2 — Andamento e Painel](Plano-Épico-2-Andamento-e-Painel) · **Perfil:** Atendente

## User Story

**Como** atendente da oficina,
**quero** mover a OS pelas etapas do atendimento e enviar o orçamento ao cliente,
**para** que a oficina e o cliente saibam em que ponto está o serviço.

---

## Critérios de Aceitação

- Fluxo: Aberta → Aguardando aprovação → Em execução → Pronta → Entregue — RN-03.1
- A OS só vai para Aguardando aprovação com ao menos um item — RN-03.2
- Em Aguardando aprovação, o orçamento é aprovado (Em execução) ou devolvido para Aberta — RN-03.3
- Em Aguardando aprovação, o orçamento é enviado pelo WhatsApp com número da OS, placa, modelo, itens com valores, total e link de aprovação — RN-03.4
- A OS pode ser cancelada em qualquer status antes de Entregue — RN-03.5
- O motivo do cancelamento é obrigatório — RN-03.6
- Entregue e Cancelada são status finais — RN-03.7
- Toda mudança de status fica no histórico com data/hora — RN-03.8

> As regras completas, com as mensagens e os códigos de erro, estão em [docs/REGRAS-DE-NEGOCIO.md](https://github.com/Weberthsm/controle-de-oficina/blob/main/docs/REGRAS-DE-NEGOCIO.md).

---

## Condições de Teste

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

---

## Casos de Teste

| TC | Título | Tipo | Camada | CTs cobertas |
|---|---|---|---|---|
| TC01 | Fluxo completo do início à entrega | Positivo | Ambas | CT01, CT08 |
| TC02 | Pular etapa (Aberta → Pronta) | Negativo | API | CT01 |
| TC03 | Enviar para aprovação sem itens | Negativo | Ambas | CT02 |
| TC04 | Devolver para Aberta, ajustar itens e reenviar | Positivo | Ambas | CT03 |
| TC05 | Mensagem e link do WhatsApp com desconto e quantidade maior que 1 | Positivo | Ambas | CT04 |
| TC06 | Pedir link do WhatsApp com a OS Aberta | Negativo | API | CT04 |
| TC07 | Cancelar a partir de cada status em andamento | Positivo | API | CT05 |
| TC08 | Cancelar sem motivo ou só com espaços | Negativo | Ambas | CT06 |
| TC09 | Alterar OS Entregue ou Cancelada | Negativo | Ambas | CT07 |
| TC10 | Histórico com devolução e cancelamento na ordem | Positivo | Ambas | CT08 |
| TC11 | Desistir da entrega na confirmação | Borda | Web | CT09 |
| TC12 | Mudança de status depois de outra pessoa já ter mudado | Borda | API | CT10 |
| TC13 | Mudar status sem token | Permissão | API | CT01 |

---

## Endpoints Relacionados

| Método | Endpoint | Descrição |
|---|---|---|
| PATCH | `/api/ordens/{numero}/status` | Muda o status (com motivo no cancelamento) |
| GET | `/api/ordens/{numero}/whatsapp` | Link do WhatsApp com o orçamento e o link de aprovação |

**Exemplo de corpo da requisição** (`/api/ordens/{numero}/status`):
```json
{
  "status": "Cancelada",
  "motivo": "Cliente desistiu do serviço"
}
```

---

## Automação

Não há testes automatizados nesta versão: o prompt do projeto determina **"Não crie testes automatizados"**. Os casos acima são executados manualmente ou pela IA no navegador.

Candidatos a automação numa versão futura: transições de status permitidas e proibidas, conteúdo da mensagem do WhatsApp.
