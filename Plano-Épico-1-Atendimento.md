# Plano e Estratégia de Testes — Épico 1: Atendimento: Placa, Abertura da OS e Itens

**User Stories:** [US01](US01-Cliente-e-Veículo-pela-Placa) (Cliente e Veículo pela Placa), [US02](US02-Abertura-da-OS-e-Lançamento-de-Itens) (Abertura da OS e Lançamento de Itens)

---

## 1. Épico e Estimativa Geral de Esforço em Testes

### Descrição do Épico

O Épico 1 cobre o início do atendimento: a placa como porta de entrada (busca, cadastro rápido e histórico do veículo) e a abertura da OS com lançamento de serviços, peças e desconto. É o épico com mais regras de validação e o que define o valor cobrado do cliente, por isso concentra boa parte dos riscos de negócio.

### Estimativa de Esforço

| Épico | Esforço |
|---|---|
| Atendimento | Alto |

---

## 2. User Stories e Estimativa de Esforço em Testes

| Código | Descrição | Esforço |
|---|---|---|
| US01 | Cliente e Veículo pela Placa | Médio |
| US02 | Abertura da OS e Lançamento de Itens | Alto |

---

## 3. Condições de Teste e Camadas

### US01 — Cliente e Veículo pela Placa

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

### US02 — Abertura da OS e Lançamento de Itens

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

## 4. Missões de Teste Exploratório

**Explore** as validações de placa na busca e no cadastro rápido
**Com** a massa de placas válidas e inválidas (formato antigo, Mercosul, minúsculas, hífen, acentos, espaços)
**Para** descobrir entradas aceitas ou recusadas indevidamente e duplicidades por grafias equivalentes

---

**Explore** o cálculo do total da OS
**Com** muitos itens, quantidades altas, centavos e desconto nos limites (0%, 7,5%, 10%)
**Para** descobrir diferenças de arredondamento entre detalhe, painel, encerradas e mensagem do WhatsApp

---

**Explore** a regra do km mínimo e da OS em andamento
**Com** sequências de abrir, cancelar e reabrir OS para o mesmo veículo
**Para** descobrir caminhos que permitam duas OS em andamento ou km menor que o anterior

---

## 5. Testes Não Funcionais

| Tipo | Teste | Resultado Esperado |
|---|---|---|
| **Segurança** | Texto com marcação HTML em modelo, cliente, relato e descrição é exibido literalmente | Nenhum script é executado; o texto aparece com os sinais &lt; e &gt; |
| **Usabilidade** | Busca, cadastro e abertura da OS no celular (375 px) | Sem rolagem horizontal; campos numéricos abrem o teclado numérico |
| **Performance** | Busca pela placa e abertura da OS | Resposta da API em até 700 ms em condições normais de uso |

---

## 6. Automação de Testes

Testes automatizados com **Playwright + TypeScript** (camadas de API e tela), na pasta [`tests/`](https://github.com/Weberthsm/controle-de-oficina/tree/main/tests) do repositório, rodando no GitHub Actions em todo pull request para a `main`.

| User Story | Situação | Camadas | Testes | Casos cobertos |
|---|---|---|---|---|
| [US01](US01-Cliente-e-Veículo-pela-Placa) | Pendente — candidatos: validação e normalização da placa, limites do ano e do WhatsApp, placa duplicada | — | — | — |
| [US02](US02-Abertura-da-OS-e-Lançamento-de-Itens) | Automatizada | API e tela | 48 | 18 de 18 |

Arquivos, cobertura por caso de teste e comandos estão na seção **Automação** de cada User Story.

---

## 7. Mapeamento dos Dados de Teste

| Dado | Tipo | Responsável | Status |
|---|---|---|---|
| Placas válidas, inválidas e duplicadas | Valor estático de teste (PLACAS-TESTE) | QA | Criado |
| 6 veículos (ABC1234, BRA2E19, QWE4R56, MNO5678, RIO7B34, KLM3N45) | Massa de teste (seed) | QA | Criado |
| Veículo sem OS (KLM3N45) | Massa de teste (seed) | QA | Criado |
| OS Aberta sem itens (OS nº 6, km 45.200) | Massa de teste (seed) | QA | Criado |
| Itens para cálculo: 1 × 150,00 + 2 × 89,90 com 5% = R$ 313,31 | Valor estático de teste | QA | Criado |
| Placa não cadastrada (XYZ0A00) | Valor estático de teste | QA | Criado |

> Os dados de teste são recriados a cada início da API (banco em memória). Lista completa no [README](https://github.com/Weberthsm/controle-de-oficina#dados-de-teste-inclu%C3%ADdos).

---

## 8. Defeitos Conhecidos

| ID | Defeito | Camada |
|---|---|---|
| 001 | O km mínimo considera também OS canceladas: uma OS cancelada por km digitado errado impede corrigir o valor na próxima OS (dúvida de regra em aberto) | API |
| 002 | O WhatsApp aceita número fixo (10 dígitos), para o qual o link do WhatsApp não funciona | API |
| 003 | Não há limite máximo para quantidade e valor unitário dos itens | API |
