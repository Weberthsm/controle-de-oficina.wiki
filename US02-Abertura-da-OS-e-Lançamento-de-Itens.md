# US02 — Abertura da OS e Lançamento de Itens

**Épico:** [Épico 1 — Atendimento](Plano-Épico-1-Atendimento) · **Perfil:** Atendente

## User Story

**Como** atendente da oficina,
**quero** abrir uma Ordem de Serviço para o veículo e lançar os serviços e peças,
**para** registrar o orçamento com o valor correto a cobrar do cliente.

---

## Critérios de Aceitação

- Cada OS recebe um número sequencial automático, sem repetição — RN-02.1
- O km atual é obrigatório e é um número inteiro — RN-02.2
- O km não pode ser menor que o da última OS do mesmo veículo — RN-02.3
- O relato do cliente é obrigatório — RN-02.4
- Um veículo só pode ter uma OS em andamento — RN-02.5
- Cada item tem tipo (Serviço ou Peça) e descrição — RN-02.6
- A quantidade é um número inteiro maior que zero — RN-02.7
- O valor unitário é maior que zero, com no máximo 2 casas decimais — RN-02.8
- Total = soma de (quantidade × valor unitário) − desconto, arredondado ao centavo — RN-02.9
- O desconto é um percentual de 0% a 10% — RN-02.10
- Os valores são exibidos em reais com duas casas decimais — RN-02.11
- Itens e desconto só podem ser alterados com a OS Aberta — RN-02.12

> As regras completas, com as mensagens e os códigos de erro, estão em [docs/REGRAS-DE-NEGOCIO.md](https://github.com/Weberthsm/controle-de-oficina/blob/main/docs/REGRAS-DE-NEGOCIO.md).

---

## Condições de Teste

| ID | Condição | Resultado Esperado | Camada |
|---:|---|---|---|
| 1 | Abrir OS com km e relato válidos | OS criada com status Aberta, data/hora de abertura e registro no histórico | Ambas |
| 2 | Numerar as OS em sequência, sem repetir, inclusive após cancelamentos | Cada nova OS recebe o número seguinte | API |
| 3 | Exigir km informado e inteiro | Não abrir a OS: "Informe o km atual." / "O km deve ser um número inteiro, sem pontos (ex.: 45200)." | API |
| 4 | Impedir km menor que o da última OS do veículo (inclusive cancelada) | Não abrir a OS: 422 "O km não pode ser menor que &lt;km&gt; (informado na OS nº &lt;n&gt;)." | API |
| 5 | Exigir relato do cliente | Não abrir a OS com relato vazio ou só com espaços | API |
| 6 | Impedir OS para veículo não cadastrado | Não abrir a OS: 404 "Veículo não cadastrado." | API |
| 7 | Permitir só uma OS em andamento por veículo | Não abrir a OS: 409 "Este veículo já tem a OS nº &lt;n&gt; em andamento…" | Ambas |
| 8 | Exigir tipo (Serviço ou Peça) e descrição do item | Não incluir o item | API |
| 9 | Exigir quantidade inteira maior que zero | Não incluir o item com 0, negativo, decimal ou texto | API |
| 10 | Exigir valor unitário maior que zero, com até 2 casas | Não incluir o item com 0, 3 casas decimais ou separador de milhar | API |
| 11 | Calcular o total com desconto, arredondando ao centavo | Total igual em detalhe, painel, encerradas e WhatsApp | Ambas |
| 12 | Aceitar desconto somente de 0% a 10% | Não aplicar desconto fora do intervalo: "O desconto deve ser de 0% a 10%." | API |
| 13 | Recalcular o total ao editar ou remover item | Item atualizado ou removido e total recalculado | Ambas |
| 14 | Bloquear itens e desconto fora do status Aberta | Não alterar: 422 "Itens e desconto só podem ser alterados com a OS Aberta." | Ambas |
| 15 | Exibir valores em reais com separador de milhar e duas casas | Valores no formato R$ 1.234,56 | Web |

---

## Casos de Teste

| TC | Título | Tipo | Camada | CTs cobertas | Automatizado |
|---|---|---|---|---|---|
| TC01 | Abrir OS para veículo sem OS anterior | Positivo | Ambas | CT01, CT02 | API e tela |
| TC02 | Numeração continua após cancelamento e reinício da tela | Positivo | API | CT02 | API |
| TC03 | Abrir OS sem km e sem relato | Negativo | API | CT03, CT05 | API e tela |
| TC04 | Km com ponto, vírgula ou texto | Negativo | API | CT03 | API |
| TC05 | Km igual ao da última OS é aceito; 1 km a menos é recusado | Borda | API | CT04 | API |
| TC06 | Km menor que o de uma OS cancelada | Borda | API | CT04 | API e tela |
| TC07 | Abrir OS para placa não cadastrada | Negativo | API | CT06 | API |
| TC08 | Abrir segunda OS com uma em andamento | Negativo | Ambas | CT07 | API e tela |
| TC09 | Nova OS liberada depois de Entregue ou Cancelada | Positivo | API | CT07 | API |
| TC10 | Incluir item de Serviço e de Peça com quantidade maior que 1 | Positivo | Ambas | CT08, CT09, CT10 | API e tela |
| TC11 | Item com tipo inválido, descrição vazia, quantidade 0 e valor 0,001 | Negativo | API | CT08, CT09, CT10 | API e tela |
| TC12 | Total com 5% de desconto (329,80 → 313,31) | Positivo | Ambas | CT11 | API e tela |
| TC13 | Arredondamento do desconto ao centavo (10,05 com 10% → 9,04) | Borda | API | CT11 | API |
| TC14 | Desconto nos limites (0, 7,5 e 10 aceitos; 10,01 e 15 recusados) | Borda | API | CT12 | API e tela |
| TC15 | Editar item recalcula sem duplicar; remover item recalcula | Positivo | Ambas | CT13 | API e tela |
| TC16 | Incluir item ou aplicar desconto em OS Aguardando aprovação | Negativo | Ambas | CT14 | API e tela |
| TC17 | Valor com milhar exibido como R$ 1.234,56 | Positivo | Web | CT15 | Tela |
| TC18 | Incluir item sem token | Permissão | API | CT08 | API |

---

## Endpoints Relacionados

| Método | Endpoint | Descrição |
|---|---|---|
| POST | `/api/ordens` | Abre uma OS |
| GET | `/api/ordens/{numero}` | Detalhe da OS |
| POST | `/api/ordens/{numero}/itens` | Inclui um item |
| PUT | `/api/ordens/{numero}/itens/{itemId}` | Altera um item |
| DELETE | `/api/ordens/{numero}/itens/{itemId}` | Remove um item |
| PATCH | `/api/ordens/{numero}/desconto` | Aplica o desconto percentual |

**Exemplo de corpo da requisição** (`/api/ordens`):
```json
{
  "tipo": "Peça",
  "descricao": "Pastilha de freio",
  "quantidade": 2,
  "valorUnitario": 89.9
}
```

---

## Automação

Automatizada com **Playwright + TypeScript** (pasta [`tests/`](https://github.com/Weberthsm/controle-de-oficina/tree/main/tests) do repositório): **48 testes**, cobrindo 18 de 18 casos de teste. A coluna **Automatizado** da tabela de casos mostra em que camada cada um roda.

| Arquivo | Camada | Testes |
|---|---|---|
| [`tests/ordens/api/abertura-os.api.spec.ts`](https://github.com/Weberthsm/controle-de-oficina/blob/main/tests/ordens/api/abertura-os.api.spec.ts) | API | 12 |
| [`tests/ordens/api/itens-os.api.spec.ts`](https://github.com/Weberthsm/controle-de-oficina/blob/main/tests/ordens/api/itens-os.api.spec.ts) | API | 24 |
| [`tests/ordens/web/abertura-os.web.spec.ts`](https://github.com/Weberthsm/controle-de-oficina/blob/main/tests/ordens/web/abertura-os.web.spec.ts) | Tela | 4 |
| [`tests/ordens/web/itens-os.web.spec.ts`](https://github.com/Weberthsm/controle-de-oficina/blob/main/tests/ordens/web/itens-os.web.spec.ts) | Tela | 8 |

Cada teste cria a própria massa pela API (veículo com placa aleatória e OS nova), então os testes são independentes entre si e dos dados de teste.

**Como rodar** (na raiz do repositório):

```bash
npm run test:api   # só API
npm run test:e2e   # só tela
npm test           # as duas camadas
```

**Integração contínua:** os testes rodam no GitHub Actions em todo pull request para a `main` ([![Testes](https://github.com/Weberthsm/controle-de-oficina/actions/workflows/testes.yml/badge.svg?event=pull_request)](https://github.com/Weberthsm/controle-de-oficina/actions/workflows/testes.yml)).
