# PlantFish — Base de Dados Raw
## Contexto
Dados operacionais brutos da PlantFish, extraídos dos sistemas transacionais.
Esses dados refletem características comuns de ambientes operacionais reais:
duplicidades, inconsistências de formato, registros órfãos e granularidade operacional.

## Tabelas

### products.csv
Catálogo de produtos fabricados pela PlantFish.
| Campo | Tipo | Descrição |
|-------|------|-----------|
| product_id | string | Identificador único do produto |
| product_name | string | Nome comercial do produto |
| category | string | Categoria (Peixe, Crustáceo, Molusco) |
| weight_g | integer | Peso da embalagem em gramas |
| unit_price_brl | float | Preço de tabela em BRL |
| sku | string | Código de estoque |
| launch_date | date | Data de lançamento |

### customers.csv
Cadastro de clientes (B2B e B2C). E-mails substituídos por hash SHA-256 (16 chars).
| Campo | Tipo | Descrição |
|-------|------|-----------|
| customer_id | string | Identificador único |
| email_hash | string | Hash SHA-256 truncado do e-mail |
| segment | string | B2B ou B2C |
| company_name | string/null | Razão social (B2B apenas) |
| city | string/null | Cidade (pode conter nulos) |
| state | string/null | UF |
| signup_date | date | Data de cadastro |

### printers.csv
Cadastro das impressoras 3D de alimentos.
| Campo | Tipo | Descrição |
|-------|------|-----------|
| printer_id | string | Identificador único |
| model | string | Modelo do equipamento |
| max_output_g_per_h | integer | Capacidade máxima em g/hora |
| production_line | string | Linha de produção |
| acquisition_date | date | Data de aquisição |
| status | string | Estado atual |

### raw_material_purchases.csv
Compras de matérias-primas em lote.
⚠️ Atenção: o campo supplier_name contém variações de nome para o mesmo fornecedor.
| Campo | Tipo | Descrição |
|-------|------|-----------|
| batch_id | string | ID do lote de matéria-prima |
| material_name | string | Nome da matéria-prima |
| supplier_name | string | Nome do fornecedor (pode ter typos/variações) |
| quantity | float | Quantidade adquirida |
| unit | string | Unidade de medida (kg, L) |
| unit_cost_brl | float | Custo unitário em BRL |
| total_cost_brl | float | Custo total em BRL |
| purchase_date | date | Data do pedido de compra |
| delivery_date | date | Data de entrega |
| quality_grade | string/null | Grau de qualidade (A/B/C) — pode ser nulo |
| notes | string/null | Observações adicionais |

### production_orders.csv
Ordens de produção das impressoras 3D.
⚠️ Atenção: alguns batch_id não possuem correspondência em raw_material_purchases.
| Campo | Tipo | Descrição |
|-------|------|-----------|
| production_id | string | Identificador único da ordem |
| product_id | string | Produto fabricado |
| batch_id | string | Lote de matéria-prima utilizado |
| printer_id | string | Impressora utilizada |
| start_datetime | datetime | Início da produção |
| end_datetime | datetime | Fim da produção |
| qty_produced_units | integer | Unidades produzidas |
| qty_rejected_units | integer | Unidades rejeitadas no controle de qualidade |
| rejection_rate_pct | float | Taxa de rejeição (%) |
| operator_id | string | Operador responsável |

### sales.csv
Transações de venda de produtos.
⚠️ Atenção: sale_date pode estar no formato DD/MM/YYYY ou YYYY-MM-DD. Há registros duplicados.
| Campo | Tipo | Descrição |
|-------|------|-----------|
| order_id | string | ID do pedido (pode ter duplicatas) |
| customer_id | string | Cliente |
| product_id | string | Produto vendido |
| quantity | integer | Quantidade |
| unit_price_brl | float | Preço unitário em BRL |
| total_price_brl | float | Valor total em BRL |
| sale_date | date | Data da venda (formatos mistos!) |
| channel | string | Canal de venda |
| status | string | Status do pedido |
| payment_method | string | Forma de pagamento |

### lead_events.csv
Eventos do funil de marketing (uma linha por evento, por cliente).
⚠️ Atenção: utm_source pode ser nulo em algumas linhas.
| Campo | Tipo | Descrição |
|-------|------|-----------|
| event_id | string | Identificador único do evento |
| customer_id | string | Cliente relacionado |
| event_type | string | Tipo de evento (page_view, signup, email_open, etc.) |
| event_timestamp | datetime | Timestamp do evento |
| channel | string | Canal de origem |
| utm_source | string/null | Parâmetro UTM source |
| utm_campaign | string/null | Parâmetro UTM campaign |
| page_url | string/null | URL visitada (apenas para page_view) |

## Problemas de Qualidade Intencionais
| Tabela | Problema | Onde |
|--------|----------|------|
| sales | Datas em dois formatos (YYYY-MM-DD e DD/MM/YYYY) | sale_date |
| sales | ~2,5% de registros duplicados | order_id |
| raw_material_purchases | Mesmo fornecedor com nomes diferentes (typos) | supplier_name |
| raw_material_purchases | ~6% de quality_grade nulos | quality_grade |
| production_orders | ~4% de batch_id sem correspondência nas compras | batch_id |
| customers | ~9% de city nulos | city |
| lead_events | utm_source nulo em ~7% dos eventos | utm_source |

## Relacionamentos
- sales.product_id → products.product_id
- sales.customer_id → customers.customer_id
- production_orders.product_id → products.product_id
- production_orders.printer_id → printers.printer_id
- production_orders.batch_id → raw_material_purchases.batch_id (⚠️ nem sempre existe)
- lead_events.customer_id → customers.customer_id
