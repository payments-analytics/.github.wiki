# 🎯 Dataset Payments Analytics 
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
    <td style="background-color: #cccccc">Link para Query</td>
    <td style="background-color: #ffffff"><a href="./consultas_agendadas/gmv/payments_gmv_monthly_results.sql">Query</a></td>
  </tr>
  <tr>
    <td style="background-color: #cccccc">Índice</td>
    <td style="background-color: #ffffff">
      <ul style="list-style-type: none; padding-left: 0;">
        <li>🛢️ Estrutura da Tabela</li>
        <li>👩🏻‍💻 Exemplos de Uso</li>
        <li>🗃️ Fontes Utilizadas</li>
      </ul>
    </td>
  </tr>
</table>

### 🛢️ Estrutura da Tabela

|Coluna | Descrição|
|-----------|----------|
|TPV | Volume total de transações retirando os cancelamentos e chargebacks da Pagarme SMB |`TPV_Pagarme_SMB`
| `payments_gmv_monthly_results`| 21:00 | [Query](./consultas_agendadas/gmv/payments_gmv_monthly_results.sql) | GMV por mês| • Boleto Stone <br> • Boleto PSP SMB e KA <br> • Boleto GTW SMB e KA <br> • TPV Pagarme SMB e KA <br> • Pix Pagarme SMB e KA  <br> • Gtw exStone Pagarme SMB	e Pagarme KA  <br> • TPV PP, Ton, Stone, Link Stone, Link Ton, Tap Ton e Total <br> • Pix Pagarme SMB e KA <br> • Pix POS Ton e Stone <br> • GMV Total <br> • Van_Stone|





