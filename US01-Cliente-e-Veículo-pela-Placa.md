# US01 — Cliente e Veículo pela Placa

**Épico:** [Épico 1 — Atendimento](Plano-Épico-1-Atendimento) · **Perfil:** Atendente

## User Story

**Como** atendente da oficina,
**quero** encontrar o veículo e o cliente digitando a placa, ou cadastrá-los rapidamente quando não existirem,
**para** iniciar o atendimento sem redigitar dados e com o histórico do veículo à vista.

---

## Critérios de Aceitação

- A placa é aceita no formato antigo, com ou sem hífen (`ABC1234`, `ABC-1234`) — RN-01.1
- A placa é aceita no formato Mercosul (`ABC1D23`); Mercosul com hífen é recusada — RN-01.2
- Maiúsculas e minúsculas na placa não fazem diferença — RN-01.3
- A placa é gravada em maiúsculas e sem hífen — RN-01.4
- Não pode existir mais de um veículo com a mesma placa — RN-01.5
- Placa cadastrada mostra veículo, cliente e histórico de OS — RN-01.6
- Placa não cadastrada leva ao cadastro rápido (placa, marca/modelo, ano, cliente e WhatsApp) — RN-01.7
- Marca/modelo e nome do cliente são obrigatórios — RN-01.8
- O ano fica entre 1950 e o ano atual + 1 — RN-01.9
- O WhatsApp tem DDD + número (10 ou 11 dígitos) — RN-01.10

> As regras completas, com as mensagens e os códigos de erro, estão em [docs/REGRAS-DE-NEGOCIO.md](https://github.com/Weberthsm/controle-de-oficina/blob/main/docs/REGRAS-DE-NEGOCIO.md).

---

## Condições de Teste

| ID | Condição | Resultado Esperado | Camada |
|---:|---|---|---|
| 1 | Aceitar placa no formato antigo, com e sem hífen | Placa aceita e tratada como `ABC1234` | Ambas |
| 2 | Aceitar placa no formato Mercosul | Placa aceita (`BRA2E19`) | Ambas |
| 3 | Não diferenciar maiúsculas de minúsculas na placa | `abc-1234` encontra o mesmo veículo que `ABC1234` | Ambas |
| 4 | Recusar placa fora dos formatos (letras/números a mais ou a menos, Mercosul com hífen, posições trocadas, acento, espaço) | Não realizar a busca: 400 "Placa inválida. Use o formato ABC1234, ABC-1234 ou ABC1D23." | Ambas |
| 5 | Gravar a placa em maiúsculas e sem hífen | Veículo cadastrado com `abc-1234` aparece como `ABC1234` em todas as telas e respostas | API |
| 6 | Impedir placa duplicada, inclusive com grafias equivalentes | Não realizar o cadastro: 409 "Já existe um veículo cadastrado com esta placa." | API |
| 7 | Mostrar veículo, cliente e histórico de OS da placa cadastrada | Modelo, ano, cliente, WhatsApp formatado e OS do veículo, da mais recente para a mais antiga | Ambas |
| 8 | Direcionar placa não cadastrada ao cadastro rápido | 404 com a placa normalizada; a tela abre o cadastro rápido | Ambas |
| 9 | Exigir marca/modelo e nome do cliente | Não realizar o cadastro com campos vazios ou só com espaços | API |
| 10 | Validar o ano entre 1950 e o ano atual + 1 | Não realizar o cadastro fora do intervalo ou com ano não inteiro | API |
| 11 | Validar WhatsApp com 10 ou 11 dígitos, aceitando parênteses, espaço e hífen | Não realizar o cadastro com 9 ou 12 dígitos ou letras; grava somente os dígitos | API |
| 12 | Recusar campos não previstos no cadastro | Não realizar o cadastro: 400 "O campo "&lt;nome&gt;" não é permitido." | API |

---

## Casos de Teste

| TC | Título | Tipo | Camada | CTs cobertas |
|---|---|---|---|---|
| TC01 | Busca com placa antiga sem e com hífen encontra o veículo | Positivo | Ambas | CT01, CT03 |
| TC02 | Busca com placa Mercosul em minúsculas encontra o veículo | Positivo | Ambas | CT02, CT03 |
| TC03 | Limites dos formatos (AAA0000, ZZZ9999, XYZ0A00, ZZZ9Z99) são aceitos | Borda | API | CT01, CT02 |
| TC04 | Placas com quantidade errada de caracteres são recusadas | Negativo | Ambas | CT04 |
| TC05 | Placa Mercosul com hífen ou posições trocadas é recusada | Negativo | Ambas | CT04 |
| TC06 | Placa com espaço, acento ou separador diferente é recusada | Negativo | API | CT04 |
| TC07 | Cadastro rápido de placa não cadastrada | Positivo | Ambas | CT08, CT05 |
| TC08 | Placa cadastrada mostra dados do veículo e histórico ordenado | Positivo | Ambas | CT07 |
| TC09 | Cadastro com placa já existente em outra grafia | Negativo | API | CT06 |
| TC10 | Cadastro sem marca/modelo e sem nome do cliente | Negativo | API | CT09 |
| TC11 | Ano nos limites (1949, 1950, ano atual + 1, ano atual + 2) | Borda | API | CT10 |
| TC12 | Ano não numérico ou enviado como texto | Negativo | API | CT10 |
| TC13 | WhatsApp formatado com 10 e 11 dígitos é aceito e gravado só com dígitos | Positivo | API | CT11 |
| TC14 | WhatsApp com 9 dígitos, 12 dígitos ou letras | Negativo | API | CT11 |
| TC15 | Cadastro com campo extra não previsto | Negativo | API | CT12 |
| TC16 | Busca e cadastro sem token | Permissão | API | CT08 |

---

## Endpoints Relacionados

| Método | Endpoint | Descrição |
|---|---|---|
| GET | `/api/veiculos/{placa}` | Busca o veículo pela placa (404 com a placa normalizada se não existir) |
| POST | `/api/veiculos` | Cadastro rápido de veículo e cliente |
| GET | `/api/veiculos` | Lista os veículos cadastrados |
| GET | `/api/ordens?placa={placa}` | Histórico de OS do veículo |

**Exemplo de corpo da requisição** (`/api/veiculos`):
```json
{
  "placa": "xyz-0a00",
  "modelo": "Fiat Uno",
  "ano": 2020,
  "cliente": "Gabriel Costa",
  "whatsapp": "(11) 98765-4321"
}
```

---

## Automação

Não há testes automatizados nesta versão: o prompt do projeto determina **"Não crie testes automatizados"**. Os casos acima são executados manualmente ou pela IA no navegador.

Candidatos a automação numa versão futura: validação e normalização da placa, limites do ano e do WhatsApp, placa duplicada.
