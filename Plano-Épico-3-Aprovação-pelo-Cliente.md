# Plano e Estratégia de Testes — Épico 3: Aprovação do Orçamento pelo Cliente

**User Stories:** [US05](US05-Aprovação-do-Orçamento-pelo-Cliente) (Aprovação do Orçamento pelo Cliente)

---

## 1. Épico e Estimativa Geral de Esforço em Testes

### Descrição do Épico

O Épico 3 cobre o link público que o cliente recebe pelo WhatsApp para aprovar ou recusar o orçamento sem login. É a única parte da aplicação aberta à internet sem token, por isso combina regras de negócio (validade, resposta única, invalidação ao reenviar) com cuidados de segurança (código impossível de adivinhar, dados mascarados e limite de tentativas).

### Estimativa de Esforço

| Épico | Esforço |
|---|---|
| Aprovação pelo Cliente | Alto |

---

## 2. User Stories e Estimativa de Esforço em Testes

| Código | Descrição | Esforço |
|---|---|---|
| US05 | Aprovação do Orçamento pelo Cliente | Alto |

---

## 3. Condições de Teste e Camadas

### US05 — Aprovação do Orçamento pelo Cliente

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

## 4. Missões de Teste Exploratório

**Explore** o ciclo de vida do link
**Com** reenvios, devoluções, cancelamentos e links vencidos (VALIDADE_LINK_HORAS baixo)
**Para** descobrir links antigos que ainda aceitam resposta ou orçamentos desatualizados aprovados

---

**Explore** a disputa entre cliente e atendente
**Com** o cliente respondendo no link enquanto o atendente aprova pela tela
**Para** descobrir dupla aprovação ou histórico inconsistente

---

**Explore** a página pública com códigos inventados ou alterados
**Com** variações de tamanho, caracteres e muitas tentativas seguidas
**Para** descobrir vazamento de dados ou ausência de limite de tentativas

---

## 5. Testes Não Funcionais

| Tipo | Teste | Resultado Esperado |
|---|---|---|
| **Segurança** | Página pública não mostra nome completo nem telefone | Só o primeiro nome e o telefone mascarado, ex.: (21) ****-7890 |
| **Segurança** | Só o hash do código do link fica gravado | Ler o banco não permite montar um link válido |
| **Segurança** | Limite de tentativas na página pública | Mais de 20 requisições por minuto pelo mesmo IP recebem 429 |
| **Usabilidade** | Página do cliente no celular | Sem rolagem horizontal; botões e campos usáveis com uma mão |

---

## 6. Automação de Testes

Testes automatizados com **Playwright + TypeScript** (camadas de API e tela), na pasta [`tests/`](https://github.com/Weberthsm/controle-de-oficina/tree/main/tests) do repositório, rodando no GitHub Actions em todo pull request para a `main`.

| User Story | Situação | Camadas | Testes | Casos cobertos |
|---|---|---|---|---|
| [US05](US05-Aprovação-do-Orçamento-pelo-Cliente) | Pendente — candidatos: ciclo de vida do link (pendente, respondido, vencido, invalidado), resposta única, limite de tentativas | — | — | — |

Arquivos, cobertura por caso de teste e comandos estão na seção **Automação** de cada User Story.

---

## 7. Mapeamento dos Dados de Teste

| Dado | Tipo | Responsável | Status |
|---|---|---|---|
| OS nº 5 em Aguardando aprovação com link pendente | Massa de teste (seed) | QA | Criado |
| OS nº 3 aprovada pelo cliente (Bruna Alves) | Massa de teste (seed) | QA | Criado |
| OS nº 2 com link invalidado (cancelada) | Massa de teste (seed) | QA | Criado |
| Link vencido | Configuração (VALIDADE_LINK_HORAS=0.001) | QA | Criado sob demanda |
| Código inexistente (ex.: codigoinexistente123456789) | Valor estático de teste | QA | Criado |

> Os dados de teste são recriados a cada início da API (banco em memória). Lista completa no [README](https://github.com/Weberthsm/controle-de-oficina#dados-de-teste-inclu%C3%ADdos).

---

## 8. Defeitos Conhecidos

| ID | Defeito | Camada |
|---|---|---|
| 001 | Em desenvolvimento, as chamadas passam pelo proxy do Vite e chegam à API com o mesmo IP: o limite de 20 tentativas por minuto vale para todos os clientes juntos | API |
| 002 | A API não está configurada para confiar no proxy (trust proxy), então o IP registrado na resposta do cliente é o do proxy | API |
| 003 | Quando o link vencido é renovado ao gerar o WhatsApp, a tela da OS só mostra a nova validade depois de recarregar | Web |
