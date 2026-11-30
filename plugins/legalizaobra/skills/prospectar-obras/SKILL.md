---
name: prospectar-obras
description: Achar obras novas no Mapa de obras (cadastro público do CNO) e acompanhar clientes no CRM do LegalizaObra. Use quando o usuário quiser encontrar obras registradas há pouco tempo numa cidade, colocar uma obra no CRM, mudar um cliente de etapa, anotar um contato ou estimar o INSS de um cliente do CRM. Só para contas de empresa com assinatura ativa.
---

# Mapa de obras e CRM

O **Mapa de obras** mostra as obras registradas no CNO da Receita Federal. É uma lista de obras que ainda podem precisar regularizar o INSS. O **CRM** é o quadro de clientes da conta, separados por etapa da venda.

## Antes de começar

Chame `get_my_account`. O Mapa de obras e o CRM são só para contas com `account_type` = `company` e `subscription_status` `active` ou `trialing`.

- Sem isso, as ferramentas do CRM falham com "O CRM e o Mapa de obras são só para contas de empresa com assinatura ativa."
- `search_cno_obras` devolve `locked: true` e só o `total` de obras.

Nesses casos, diga ao usuário quantas obras existem e que o plano de empresa é contratado no app (https://legalizaobra.com).

## 1. Achar obras no Mapa de obras

1. `list_cno_cities(uf)` lista as cidades do estado que têm obras, com a quantidade (`count`).
2. `search_cno_obras(uf, city?, neighborhood?, registered_within_days?, responsible_type?, min_area?, page?, page_size?)`:
   - `city`: o `name` exatamente como veio de `list_cno_cities`.
   - `neighborhood`: parte do nome do bairro.
   - `registered_within_days`: `30`, `90` (padrão), `180` ou `365`. A busca traz as obras registradas no CNO nesse período.
   - `responsible_type`: `pf` (o dono é pessoa física) ou `pj` (o dono é empresa).
   - `min_area`: área mínima em m².
   - `page_size`: até 100 (padrão 50). `total` diz quantas obras a busca achou. Para ver mais, peça a próxima `page`.
3. Mostre de cada obra: o nome (`company_name` ou `name`), o endereço (`street`, `number`, `neighborhood`, `city`), a área (`area`), o início (`start_date`) e o registro (`registered_at`).
4. `get_cno_obra(cno)` mostra uma obra só.

## 2. Colocar uma obra no CRM

`add_prospect_from_cno(cno)`:

- Cria um cliente com o nome do responsável pela obra no CNO e coloca o cliente na etapa `prospecting`.
- Se a obra tem área, faz uma estimativa do INSS. A estimativa supõe 12 meses de obra, casa unifamiliar, alvenaria e construção nova.
- Se já existe um cliente com o mesmo CNO ou o mesmo CNPJ, usa esse cliente. Nesse caso, `created` vem `false`. Diga ao usuário que o cliente já estava na conta.

Erros:

| Mensagem | O que fazer |
|---|---|
| "Esta obra não tem nome do responsável no CNO." | Não dá para criar o cliente. Escolha outra obra, ou crie o cliente com `create_client` (skill `cadastrar-obra`). |
| "Esta obra saiu da lista do CNO." | A obra não está mais ativa no CNO. Escolha outra. |

O cliente novo não tem e-mail nem telefone. Antes de mandar orçamento, contrato ou criar a obra, peça o e-mail e o telefone ao usuário e complete com `update_client` (skill `cadastrar-obra`). O CPF/CNPJ do cliente não passa por aqui: o usuário cadastra o documento no app (https://legalizaobra.com).

## 3. Acompanhar os clientes no CRM

Etapas (`stage`):

| Valor | Quer dizer |
|---|---|
| `prospecting` | Cliente em prospecção, ainda sem contato. |
| `contacted` | O usuário já falou com o cliente. |
| `quote_sent` | O orçamento foi enviado. |
| `negotiating` | Em negociação. |
| `won` | Fechou. |
| `lost` | Perdeu. |

O sistema avança a etapa sozinho: criar um orçamento leva para `quote_sent`; contrato assinado ou obra criada leva para `won`.

- `get_crm_board()`: todos os clientes do CRM, com etapa, próximo contato (`next_contact_at`), valor estimado (`estimated_value`), último orçamento e a estimativa do INSS.
- `get_crm_client(client_id)`: um cliente do CRM, com a simulação, os orçamentos e as obras dele.
- `list_client_activities(client_id)`: o histórico do cliente (anotações, mudanças de etapa, orçamentos, contratos, obras).
- `add_client_note(client_id, body)`: anota um contato (até 5000 caracteres). Cada chamada cria uma anotação nova: não chame de novo para a mesma anotação.
- `update_crm_card(client_id, changes={…})`: mande só os campos que mudam.
  - Mudar de etapa: `stage`.
  - Marcar como perdido: `stage: "lost"`, com `lost_reason` opcional (até 200 caracteres). `lost_reason` só vai junto com a mudança para `lost`.
  - Tirar do CRM: `stage: null`. O cliente continua na conta. Confirme antes.
  - Próximo contato: `next_contact_at` (AAAA-MM-DD). Valor estimado do negócio: `estimated_value` (em reais, ≥ 0). `null` apaga o campo.

## 4. Estimar o INSS de um cliente do CRM

`save_crm_simulation(client_id, inputs={…})` refaz a estimativa do cliente com os dados reais da obra. Os campos são os mesmos de `simulate_inss_costs` (skill `simular-inss-e-orcamento`): `state`, `start_date`, `end_date?`, `used_concreto_usinado?`, `main_areas`, `complementary_areas`.

- Se `assumed_fields` em `get_crm_client` não está vazio, a estimativa usou valores supostos. Pergunte ao usuário os dados reais e salve de novo.
- Para fazer o orçamento, use `create_quote_from_simulation(simulation_id, quote={client_id, service_price})` com o `simulation.id` de `get_crm_client` (skill `simular-inss-e-orcamento`).
