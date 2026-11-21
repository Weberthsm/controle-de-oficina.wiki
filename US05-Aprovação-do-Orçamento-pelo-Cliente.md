# US05 — Aprovação do Orçamento pelo Cliente

**Épico:** [Épico 3 — Aprovação pelo Cliente](Plano-Épico-3-Aprovação-pelo-Cliente) · **Perfil:** Cliente da oficina

## User Story

**Como** cliente da oficina,
**quero** aprovar ou recusar o orçamento pelo celular, sem precisar ligar,
**para** que o serviço comece mais rápido e fique registrado o que eu autorizei.

---

## Critérios de Aceitação

- Ao ir para Aguardando aprovação, a OS ganha um link novo, incluído na mensagem do WhatsApp — RN-05.1
- O link vale por 7 dias e só enquanto a OS está em Aguardando aprovação — RN-05.2
- Devolver ou cancelar invalida o link; reenviar gera um link novo — RN-05.3
- Para aprovar, o cliente informa o nome e confirma que leu e aprova; a OS vai para Em execução — RN-05.4
- Para recusar, o cliente informa o nome e o motivo; a OS volta para Aberta — RN-05.5
- O orçamento só pode ser respondido uma vez — RN-05.6
- O atendente continua podendo aprovar manualmente; vale quem responder primeiro — RN-05.7
- O histórico registra a origem da resposta e o nome informado — RN-05.8
- A página mostra só o primeiro nome e o telefone mascarado — RN-05.9
- O link é um código aleatório longo; só o hash fica gravado — RN-05.10
- No máximo 20 requisições por minuto por IP na página pública — RN-05.11

> As regras completas, com as mensagens e os códigos de erro, estão em [docs/REGRAS-DE-NEGOCIO.md](https://github.com/Weberthsm/controle-de-oficina/blob/main/docs/REGRAS-DE-NEGOCIO.md).

---

## Condições de Teste

| ID | Condição | Resultado Esperado | Camada |
|---:|---|---|---|
| 1 | Gerar link novo ao enviar para aprovação e incluí-lo na mensagem do WhatsApp | Link `/orcamento/<código>` presente na OS e na mensagem | Ambas |
| 2 | Abrir a página do orçamento sem login | Página com OS, modelo, placa, itens, totais e validade | Ambas |
| 3 | Mascarar os dados pessoais na página pública | Só o primeiro nome e telefone como (21) ****-7890 | Ambas |
| 4 | Recusar uso do link vencido | 410 "Este link venceu. Fale com a oficina para receber um novo." | API |
| 5 | Invalidar o link ao devolver, cancelar ou reenviar | Link anterior responde 410 "Este link foi substituído ou cancelado. Fale com a oficina." | API |
| 6 | Exigir nome e confirmação para aprovar | Não aprovar: "Informe seu nome." / "Confirme que leu e aprova o orçamento."; aprovado → Em execução | Ambas |
| 7 | Exigir nome e motivo para recusar | Não recusar sem motivo: "Informe o motivo da recusa."; recusado → Aberta com aviso | Ambas |
| 8 | Aceitar uma única resposta por link | Segunda resposta: 409 "Este orçamento já foi respondido."; a página mostra a resposta dada | Ambas |
| 9 | Valer a primeira resposta entre cliente e atendente | Depois da aprovação manual, o link mostra "aprovado pela oficina" e recusa nova resposta | Ambas |
| 10 | Registrar no histórico a origem e o nome de quem respondeu | "Aprovado pelo cliente (&lt;nome&gt;) pelo link" ou "Recusado pelo cliente (&lt;nome&gt;): &lt;motivo&gt;" | Ambas |
| 11 | Recusar código inexistente ou malformado | 404 "Link de orçamento não encontrado." | API |
| 12 | Limitar as tentativas na página pública | A partir da 21ª requisição no minuto: 429 "Muitas tentativas. Aguarde um minuto e tente de novo." | API |
| 13 | Renovar o link vencido ao gerar a mensagem do WhatsApp | Novo link válido; o vencido deixa de funcionar | API |

---

## Casos de Teste

| TC | Título | Tipo | Camada | CTs cobertas |
|---|---|---|---|---|
| TC01 | Enviar para aprovação gera link presente na OS e no WhatsApp | Positivo | Ambas | CT01 |
| TC02 | Abrir a página do link sem login e conferir os dados | Positivo | Ambas | CT02, CT03 |
| TC03 | Aprovar pelo link com nome e confirmação | Positivo | Ambas | CT06, CT10 |
| TC04 | Aprovar sem nome ou sem confirmação | Negativo | Ambas | CT06 |
| TC05 | Recusar pelo link com motivo | Positivo | Ambas | CT07, CT10 |
| TC06 | Recusar sem motivo | Negativo | Ambas | CT07 |
| TC07 | Responder duas vezes o mesmo link | Negativo | Ambas | CT08 |
| TC08 | Atendente aprova antes e cliente tenta responder | Borda | Ambas | CT09 |
| TC09 | Link antigo depois de reenviar para aprovação | Negativo | API | CT05 |
| TC10 | Link depois de devolver para Aberta ou cancelar | Negativo | API | CT05 |
| TC11 | Link vencido (VALIDADE_LINK_HORAS baixo) | Borda | API | CT04, CT13 |
| TC12 | Código inexistente e código curto | Negativo | API | CT11 |
| TC13 | Mais de 20 requisições por minuto | Borda | API | CT12 |
| TC14 | Página pública não dá acesso às rotas protegidas | Permissão | API | CT02 |

---

## Endpoints Relacionados

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/api/publico/orcamentos/{codigo}` | Orçamento que o cliente vê (sem token) |
| POST | `/api/publico/orcamentos/{codigo}/aprovar` | Cliente aprova o orçamento (sem token) |
| POST | `/api/publico/orcamentos/{codigo}/recusar` | Cliente recusa o orçamento (sem token) |
| GET | `/api/ordens/{numero}` | Situação do link em `aprovacao` (com token) |

**Exemplo de corpo da requisição** (`/api/publico/orcamentos/{codigo}/aprovar`):
```json
{
  "nome": "Carlos Lima",
  "aceite": true
}
```

---

## Automação

Não há testes automatizados nesta versão: o prompt do projeto determina **"Não crie testes automatizados"**. Os casos acima são executados manualmente ou pela IA no navegador.

Candidatos a automação numa versão futura: ciclo de vida do link (pendente, respondido, vencido, invalidado), resposta única, limite de tentativas.
