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