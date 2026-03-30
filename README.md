# PlantFish — Extração de Dados Operacionais

Exportação dos principais sistemas da PlantFish realizada em janeiro de 2025.
Os arquivos abaixo foram extraídos diretamente dos bancos de dados operacionais,
sem transformações. Dúvidas sobre os sistemas de origem, falar com o time de TI.

---

## Arquivos disponíveis

### products.csv
Tabela de produtos do catálogo atual e histórico.

| Campo | Descrição |
|-------|-----------|
| product_id | ID interno do produto |
| product_name | Nome comercial |
| category | Categoria do produto |
| weight_g | Gramagem da embalagem |
| unit_price_brl | Preço de tabela (R$) |
| sku | Código de estoque |
| launch_date | Data de lançamento no mercado |

---

### printers.csv
Cadastro das impressoras 3D de produção.

| Campo | Descrição |
|-------|-----------|
| printer_id | ID da impressora |
| model | Modelo do equipamento |
| max_output_g_per_h | Capacidade nominal em g/hora |
| production_line | Linha de produção alocada |
| acquisition_date | Data de compra |
| status | Estado atual do equipamento |

---

### customers.csv
Base de clientes cadastrados. E-mails anonimizados por política de privacidade (LGPD).

| Campo | Descrição |
|-------|-----------|
| customer_id | ID interno do cliente |
| email_hash | Hash do e-mail (SHA-256) |
| segment | Segmento: B2B ou B2C |
| company_name | Razão social (quando B2B) |
| city | Cidade |
| state | UF |
| signup_date | Data de cadastro |

---

### raw_material_purchases.csv
Ordens de compra de matérias-primas por lote.

| Campo | Descrição |
|-------|-----------|
| batch_id | ID do lote |
| material_name | Nome da matéria-prima |
| supplier_name | Nome do fornecedor |
| quantity | Quantidade adquirida |
| unit | Unidade (kg, L) |
| unit_cost_brl | Custo unitário (R$) |
| total_cost_brl | Custo total do pedido (R$) |
| purchase_date | Data do pedido |
| delivery_date | Data de entrega |
| quality_grade | Grau de qualidade do lote (A, B ou C) |
| notes | Observações do comprador |

---

### production_orders.csv
Registro das ordens de produção executadas pelas impressoras.

| Campo | Descrição |
|-------|-----------|
| production_id | ID da ordem de produção |
| product_id | Produto fabricado |
| batch_id | Lote de matéria-prima utilizado |
| printer_id | Impressora responsável |
| start_datetime | Início da produção |
| end_datetime | Fim da produção |
| qty_produced_units | Unidades produzidas |
| qty_rejected_units | Unidades reprovadas no controle de qualidade |
| rejection_rate_pct | Taxa de rejeição (%) |
| operator_id | Operador responsável |

---

### sales.csv
Transações de venda registradas nos sistemas comerciais.

| Campo | Descrição |
|-------|-----------|
| order_id | ID do pedido |
| customer_id | Cliente |
| product_id | Produto vendido |
| quantity | Quantidade |
| unit_price_brl | Preço unitário praticado (R$) |
| total_price_brl | Valor total do pedido (R$) |
| sale_date | Data da venda |
| channel | Canal de venda |
| status | Status do pedido |
| payment_method | Forma de pagamento |

---

### lead_events.csv
Eventos de marketing registrados na plataforma de automação.
Cada linha representa um evento de um contato.

| Campo | Descrição |
|-------|-----------|
| event_id | ID do evento |
| customer_id | Contato relacionado |
| event_type | Tipo de evento |
| event_timestamp | Data e hora do evento |
| channel | Canal de aquisição |
| utm_source | Parâmetro UTM source da sessão |
| utm_campaign | Parâmetro UTM campaign da sessão |
| page_url | URL visitada (quando aplicável) |
