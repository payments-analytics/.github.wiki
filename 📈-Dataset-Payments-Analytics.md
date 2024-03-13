Scripts SQL que são executados diariamente para criar e atualizar as tabelas mais importantes do conjunto de dados `payments_analytics`.

##  💰 GMV
<table>
  <tr>
    <td style="background-color: #cccccc">Nome da Tabela</td>
    <td style="background-color: #ffffff"><code>payments_gmv_monthly_results</code></td>
  </tr>
  <tr>
    <td style="background-color: #cccccc">Horário de Atualização</td>
    <td style="background-color: #ffffff">21:00</td>
  </tr>
  <tr>
    <td style="background-color: #cccccc">Descrição da Tabela</td>
    <td style="background-color: #ffffff">Resultado do GMV referente aos principais produtos por mês</td>
  </tr>
  <tr>
    <td style="background-color: #cccccc">Link Query</td>
    <td style="background-color: #ffffff"><a href="./consultas_agendadas/gmv/payments_gmv_monthly_results.sql">Query</a></td>
  </tr>
  <tr>
    <td style="background-color: #cccccc">Índice</td>
    <td style="background-color: #ffffff">
      <ul>
        <li><a href="#estrutura-da-tabela">🛢Estrutura da Tabela</a></li>
        <li><a href="#exemplos-de-uso">👨‍💻Exemplos de Uso</a></li>
        <li><a href="#fontes-utilizadas">📁Fontes Utilizadas</a></li>
      </ul>
    </td>
  </tr>
</table>

### Estrutura da Tabela
|Coluna | Descrição|
|-----------|----------|
|`TPV_Pagarme_SMB`| Volume total de transações, excluindo cancelamentos e chargebacks do canal "PAGARME - SMB"|
|`TPV_Pagarme_KA`| Volume total de transações, excluindo cancelamentos e chargebacks dos canais "(PAGARME - GRANDES CONTAS ou PAGARME - PARCEIROS)"|
|`TPV_PP`| Volume total de transações, excluindo cancelamentos e chargebacks do subcanal "Partner Program|
|`TPV_Ton`| Volume total de transações, excluindo cancelamentos e chargebacks da marca Ton|
|`TPV_Tap_Ton`|Volume total de transações, excluindo cancelamentos e chargebacks, da marca Ton cujo método de captura é "Tap Ton"|
|`TPV_Link_Ton`| Volume total de transações, excluindo cancelamentos e chargebacks, da marca Ton cujo método de captura é "Link"|
|`TPV_Stone`| Volume total de transações, excluindo cancelamentos e chargebacks da marca Stone|
|`TPV_Link_Stone`| Volume total de transações, excluindo cancelamentos e chargebacks, da marca Stone cujo método de captura é "Link"|
|`TPV_Total`| `TPV_Pagarme_SMB + TPV_Pagarme_KA + TPV_Ton+TPV_Stone + TPV_PP`|
|`Boleto_PSP_SMB`| Net TPV do canal '**PAGARME - SMB**', cujo método de pagamento é boleto e o produto é diferente de GATEWAY|
|`Boleto_PSP_KA`| Net TPV dos canais '**('PAGARME - GRANDES CONTAS' ou 'PAGARME - PARCEIROS')**', cujo método de pagamento é boleto e é diferente de GATEWAY|
|`Boleto_Gtw_SMB`| Net TPV do canal '**PAGARME - SMB**', cujo método de pagamento é boleto e o produto é GATEWAY  |
|`Boleto_PSP_KA`| Net TPV dos canais '**('PAGARME - GRANDES CONTAS' ou 'PAGARME - PARCEIROS')**', cujo método de pagamento é boleto e o produto é GATEWAY|
|`Boleto_Stone`| GMV boleto banking Stone  |
|`Pix_Pagarme_SMB` |Net TPV do canal '**PAGARME - SMB**', cujo método de pagamento é pix|
|`Pix_Pagarme_KA`| Net TPV dos canais '**('PAGARME - GRANDES CONTAS' ou 'PAGARME - PARCEIROS')**', cujo método de pagamento é pix|
|`Pix_POS_Ton`| Valor total das transações que entraram do pix via QR Code dinâmico gerado no POS Ton | 
|`Pix_POS_Stone`| Valor total das transações que entraram do pix via QR Code dinâmico gerado no POS Stone| 
|`Gtw_Pagarme_SMB`| Net TPV do canal '**PAGARME - SMB**', cujo método de pagamento é cartão de credito ou débito e o produto é GATEWAY|
|`Gtw_Pagarme_KA`| Net TPV dos canais '**('PAGARME - GRANDES CONTAS' ou 'PAGARME - PARCEIROS')**', cujo método de pagamento é cartão de credito ou débito e o produto é GATEWAY|
|`Gtw_exStone_Pagarme_SMB`| Net TPV do canal '**PAGARME - SMB**', cujo método de pagamento é cartão de credito ou débito, o produto é GATEWAY e adquirente não é "**STONE**"|
|`Gtw_exStone_Pagarme_KA`| Net TPV dos canais '**('PAGARME - GRANDES CONTAS' ou 'PAGARME - PARCEIROS')**', cujo método de pagamento é cartão de credito ou débito, o produto é GATEWAY e adquirente não é "**STONE**"|
|`Van_Stone` | GMV de Van |
|`GMV_Total`|`TPV_Total+ Gtw_exStone_Pagarme_SMB + Gtw_exStone_Pagarme_KA + Pix_Pagarme_SMB + Pix_Pagarme_KA + Pix_POS_Ton + Pix_POS_Stone + Boleto_PSP_SMB + Boleto_PSP_KA + Boleto_Gtw_SMB + Boleto_Gtw_KA + Boleto_Stone + Van_stone` |

### Exemplos de Uso

### Fontes Utilizadas
1. `dataplatform-treated-prod.cross_company.payments_cards__tpv`
1. `dataplatform-treated-prod.digital_core.fct_tpv`
1. `dataplatform-treated-prod.digital_core.dim_payment_method`
1. `dataplatform-treated-prod.digital_core.dim_service`
1. `dataplatform-treated-prod.digital_core.dim_affiliation`
1. `dataplatform-treated-prod.stonedw_legacy.dim_affiliation`
1. `dataplatform-treated-prod.digital_core.dim_processor`
1. `dataplatform-treated-prod.stonedw_legacy.dim_sales_structure`
1. `dataplatform-prd.budget_facastone.db_tiered_topline_stone_monthly`
1. `dataplatform-prd.payments_analytics.payment_link_stone_monthly_results`
1. `dataplatform-treated-prod.cross_company.payments_pix__gmv`
1. `dataplatform-prd.payments_analytics.boleto_monthly_results`
1. `dataplatform-treated-prod.digital_core.fct_gateway_boleto_volume`

## 💳 TPV
|Nome da Tabela|Horário de Atualização|Descrição da Tabela|Link Query|Índice|
|-|-|-|-|-|
|`payments_tpv_tier_segmento`|22:00|TPV por Tier e Marca|[Query]()|•[🛢Estrutura da Tabela](#estrutura-da-tabela) <br> •[👨‍💻Exemplos de Uso](#exemplos-de-uso) <br> • [📁Fontes](#fontes-utilizadas)|
|`parcelamento_stone`|21:00|TPV Stone por Parcelamento|[Query]()|•[🛢Estrutura da Tabela](#estrutura-da-tabela) <br> •[👨‍💻Exemplos de Uso](#exemplos-de-uso) <br> • [📁Fontes](#fontes-utilizadas)|

### Estrutura da Tabela

`payments_tpv_tier_segmento`
|Coluna | Descrição|
|----|-----------|
|`mes`| Mês referência (sempre representado pelo primeiro dia do mês)|
|`Indicador`|Indicadores GMV ou TPV|
|`Operacao`|Marca Stone, Ton ou Pagarme|
|`Segmento`|SMB, Micro, Key Accounts, Only Banking, Digital Natives, Partner Program e Outros|
|`GMV`|Valor númerico para o TPV ou GMV|


`parcelamento_stone`
|Coluna | Descrição|
|----|-----------|
|`month_ref`|Mês referência (sempre representado pelo primeiro dia do mês)|
|`installment_name`|• Debito<br> • Outros<br> • Credito a vista<br> • Credito lojista 2-6<br> • Credito lojista 7-12<br> • Credito lojista > 12|


### Exemplos de Uso

### Fontes Utilizadas
•

##  🚀 Novos Produtos
### Boleto
<table>
  <tr>
    <td style="background-color: #cccccc">Nome da Tabela</td>
    <td style="background-color:#ffffff"><code>boleto_tiered_monthly_results</code></td>
  </tr>
  <tr>
    <td style="background-color: #cccccc">Horário de Atualização</td>
    <td style="background-color: #ffffff">15:56</td>
  </tr>
  <tr>
    <td style="background-color: #cccccc">Descrição da Tabela</td>
    <td style="background-color: #ffffff">Resultado do crescimento da base, engajamento transacional e receita por tier e mês</td>
  </tr>
  <tr>
    <td style="background-color: #cccccc">Link Query</td>
    <td style="background-color: #ffffff"><a
    href="pay-gestao-negocio-scheduled-queries/boleto/boleto_tiered_monthly_results.sql">Query</a></td>
  </tr>
  <tr>
    <td style="background-color: #cccccc">Índice</td>
    <td style="background-color: #ffffff">
      <ul>
        <li><a href="#estrutura-da-tabela">🛢Estrutura da Tabela</a></li>
        <li><a href="#exemplos-de-uso">👨‍💻Exemplos de Uso</a></li>
        <li><a href="#fontes-utilizadas">📁Fontes Utilizadas</a></li>
      </ul>
    </td>
  </tr>
</table>

### Estrutura da Tabela
|Coluna | Descrição|
|-----------|----------|
|`gmv`| Volume total do resultado|
|`transactions`| Volume total de transações|
|`issued_boleto`| Volume total de boletos emitidos|
|`charged_boleto`| Volume total de boleto cobrado|
|`gross_revenue`|Volume total de receita bruta|
|`net_revenue`| Volume total receita liquida (descontando imposto)|
|`active_clients`| Quantidade total de clientes ativos (document)|
|`active_accounts`| Quantidade total de contas ativas (account_id)|
|`issued_active_account`| Quantidade total de faturas emitidas referentes a contas ativas|
|`new_active_accounts`| Quantidade total de novas contas ativas (account_id)|
|`new_active_gmv`| Volume total do gmv das novas contas ativas|
|`churn_accounts`| Quantidade total de contas que não transacionaram (account_id)|
|`churned_gmv`| Volume total do gmv das contas churn|
|`migrated_accounts`| Quantidade total das contas que continuam transacionando (account_id)|
|`migrated_gmv`| Volume total do gmv das contas que transacionam todo mês|
|`reactivated_accounts`| Quantidade total das contas que passaram por um periodo de churn e voltaram a transacionar (account_id)|
|`reactivated_gmv`| Volume total do gmv das contas reativadas|
### Exemplos de Uso
Analisar a base ativa e a receita gerada
``` sql
  SELECT
    DATE_TRUNC(reference_month, MONTH) AS month,
    SUM(active_clients) AS active_clients,
    SUM(net_revenue) AS revenue_net
  FROM `dataplatform-prd.payments_analytics.boleto_tiered_monthly_results`
  WHERE reference_month >= '2023-01-01' AND reference_month <= '2024-12-31' 
  GROUP BY 1
  ORDER BY 1
```
### Fontes Utilizadas
1. `dataplatform-prd.banking_analytics.banking_kpis`

### Link
<table>
  <tr>
    <td style="background-color: #cccccc">Nome da Tabela</td>
    <td style="background-color:#ffffff"><code>payment_link_stone_tiered_monthly_results</code></td>
  </tr>
  <tr>
    <td style="background-color: #cccccc">Marca</td>
    <td style="background-color: #ffffff">Stone</td>
  </tr>
  <tr>
    <td style="background-color: #cccccc">Horário de Atualização</td>
    <td style="background-color: #ffffff">18:02</td>
  </tr>
  <tr>
    <td style="background-color: #cccccc">Descrição da Tabela</td>
    <td style="background-color: #ffffff">Resultado do crescimento da base, engajamento transacional e receita por tier e mês</td>
  </tr>
  <tr>
    <td style="background-color: #cccccc">Link Query</td>
    <td style="background-color: #ffffff"><a
    href="pay-gestao-negocio-scheduled-queries/link/payment_link_stone_tiered_monthly_results.sql">Query</a></td>
  </tr>
  <tr>
    <td style="background-color: #cccccc">Índice</td>
    <td style="background-color: #ffffff">
      <ul>
        <li><a href="#estrutura-da-tabela">🛢Estrutura da Tabela</a></li>
        <li><a href="#exemplos-de-uso">👨‍💻Exemplos de Uso</a></li>
        <li><a href="#fontes-utilizadas">📁Fontes Utilizadas</a></li>
      </ul>
    </td>
  </tr>
</table>

### Estrutura da Tabela
|Coluna | Descrição|
|-----------|----------|
|`link_cohort`| Data da primeira ativação no link de pagamento|
|`stone_cohort`| Data da primeira ativação na adquirência|
|`active_clients`| Quantidade total de clientes ativos (document)|
|`new_active_clients`| Quantidade total de novas contas ativas (document)|
|`churn_clients`| Quantidade total de contas que não transacionaram (document)|
|`reactivated_clients`| Quantidade total das contas que passaram por um periodo de churn e voltaram a transacionar (document)|
|`new_active_clients_tpv`| Volume total do tpv das novas contas ativas|
|`churned_tpv`| Volume total do tpv das contas churn|
|`tpv`| Volume total do tpv das contas reativadas|
|`reactivated_tpv`| Volume total do tpv das contas reativadas|
|`tpv`| Volume total de transações processadas|
|`receita_netmdr`| Volume total da receita net mdr (parte que fica para adquirente) |
|`receita_liquida_netmdr`|Volume total da receita net mdr (parte que fica para adquirente) descontando imposto|
|`prepayment_active_clients`| Volume de clientes ativos que o gross_value > 0|
|`receita_bruta_rav`| Volume total da receita rav (recebimento antecipado das vendas)|
|`receita_liquida_rav`| Volume total da receita rav (recebimento antecipado das vendas) descontando imposto|
|`receita_liquida_transacional`| Volume total da receita liquida netmdr + receita liquida rav|
|`cof`| Volume total de custo de funding |
|`receita_net_cof`| Volume total de receita liquida netmdr + receita liquida de rav - cof|

### Exemplos de Uso
Analisar a base ativa e a receita gerada
``` sql
  SELECT
    DATE_TRUNC(reference_month, MONTH) AS month,
    SUM(active_clients) AS active_clients,
    SUM(receita_net_cof) AS revenue_net_cof
  FROM `dataplatform-prd.payments_analytics.payment_link_stone_tiered_monthly_results`
  WHERE reference_month >= '2023-01-01' AND reference_month <= '2024-12-31' 
  GROUP BY 1
  ORDER BY 1
```
### Fontes Utilizadas
1. `dataplatform-prd.payments_analytics.dim_payment_link_client`
2. `dataplatform-prd.client_affiliation_open.vw_merchant_receivable_advance_configuration`
3. `dataplatform-treated-prod.cross_company.payments_cards__tpv`
4. `dataplatform-treated-prod.stonedw_legacy.dim_affiliation`
5. `dataplatform-treated-prod.client_segmentation.db_tier_stone_ton` 
6. `dataplatform-prd.fin_controllership.vw_invoice`
7. `dataplatform-treated-prod.stonedwv0__dbo.fact_rav` 

### Link
<table>
  <tr>
    <td style="background-color: #cccccc">Nome da Tabela</td>
    <td style="background-color:#ffffff"><code>payment_link_ton_tiered_monthly_results</code></td>
  </tr>
  <tr>
    <td style="background-color: #cccccc">Marca</td>
    <td style="background-color: #ffffff">Ton
  <tr>
    <td style="background-color: #cccccc">Horário de Atualização</td>
    <td style="background-color: #ffffff">21:18</td>
  </tr>
  <tr>
    <td style="background-color: #cccccc">Descrição da Tabela</td>
    <td style="background-color: #ffffff">Resultado do crescimento da base, engajamento transacional e receita por tier e mês</td>
  </tr>
  <tr>
    <td style="background-color: #cccccc">Link Query</td>
    <td style="background-color: #ffffff"><a
    href="pay-gestao-negocio-scheduled-queries/link/payment_link_ton_tiered_monthly_results.sql">Query</a></td>
  </tr>
  <tr>
    <td style="background-color: #cccccc">Índice</td>
    <td style="background-color: #ffffff">
      <ul>
        <li><a href="#estrutura-da-tabela">🛢Estrutura da Tabela</a></li>
        <li><a href="#exemplos-de-uso">👨‍💻Exemplos de Uso</a></li>
        <li><a href="#fontes-utilizadas">📁Fontes Utilizadas</a></li>
      </ul>
    </td>
  </tr>
</table>

### Estrutura da Tabela
|Coluna | Descrição|
|-----------|----------|
|`link_cohort`| Data da primeira ativação no link de pagamento|
|`ton_cohort`| Data da primeira ativação na adquirência|
|`active_clients`| Quantidade total de clientes ativos (document)|
|`new_active_clients`| Quantidade total de novas contas ativas (document)|
|`churn_clients`| Quantidade total de contas que não transacionaram (document)|
|`reactivated_clients`| Quantidade total das contas que passaram por um periodo de churn e voltaram a transacionar (document)|
|`new_active_clients_tpv`| Volume total do tpv das novas contas ativas|
|`churned_tpv`| Volume total do tpv das contas churn|
|`reactivated_tpv`| Volume total do tpv das contas reativadas|
|`transactions`| Volume total de transações|
|`prepaid_tpv`| Volume total de tpv antecipado|
|`tpv`| Volume total de transações processadas|
|`cost_of_funding`| Volume total de custo de funding |
|`net_mdr_revenue`| Volume total da receita net mdr (parte que fica para adquirente) |
|`transactional_revenue`| Volume total da receita de transações|
|`prepayment_revenue`| Volume total da receita rav (recebimento antecipado das vendas)|
|`net_cof_revenue`| Volume total de receita liquida netmdr + receita liquida de rav - cof|

### Exemplos de Uso
Analisar a base ativa e a receita gerada
``` sql
  SELECT
    DATE_TRUNC(reference_month, MONTH) AS month,
    SUM(active_clients) AS active_clients,
    SUM(receita_net_cof) AS revenue_net_cof
  FROM `dataplatform-prd.payments_analytics.payment_ton_stone_tiered_monthly_results`
  WHERE reference_month >= '2023-01-01' AND reference_month <= '2024-12-31' 
  GROUP BY 1
  ORDER BY 1
```
### Fontes Utilizadas
1. `dataplatform-prd.ton_analytics.dim_client`
2. `dataplatform-prd.ton_analytics.base_tpv_card_by_day`
3. `dataplatform-prd.budget_facastone.db_tiers_ton_document`
4. `dataplatform-prd.ton_analytics.base_cof_card_by_day`
5. `dataplatform-prd.budget_facastone.db_tiers_ton_document` 