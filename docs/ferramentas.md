# Ferramentas

Omie expõe 44 ferramentas.

### 1. `omie_list_accounts`
**Input**: `account` (opcional)

Lista as empresas (CNPJ) Omie conectadas a este install — id, label.

### 2. `omie_list_payables`
**Input**: `page` (opcional), `page_size` (opcional), `filters` (opcional), `status` (opcional), `account` (opcional)

Lista contas a pagar (ListarContasPagar).

### 3. `omie_get_payable`
**Input**: `codigo_lancamento_omie` (opcional), `codigo_lancamento_integracao` (opcional), `account` (opcional)

Detalha uma conta a pagar (ConsultarContaPagar).

### 4. `omie_create_payable`
**Input**: `data`, `account` (opcional)

Lança (cria) uma conta a pagar (IncluirContaPagar).

### 5. `omie_update_payable`
**Input**: `data`, `account` (opcional)

Edita uma conta a pagar existente (AlterarContaPagar).

### 6. `omie_settle_payable`
**Input**: `data`, `account` (opcional)

Dá baixa (liquida/paga) uma conta a pagar (LancarPagamento).

### 7. `omie_delete_payable`
**Input**: `codigo_lancamento_omie` (opcional), `codigo_lancamento_integracao` (opcional), `account` (opcional)

APAGA (exclui em definitivo) uma conta a pagar (ExcluirContaPagar).

### 8. `omie_list_receivables`
**Input**: `page` (opcional), `page_size` (opcional), `filters` (opcional), `status` (opcional), `account` (opcional)

Lista contas a receber (ListarContasReceber).

### 9. `omie_get_receivable`
**Input**: `codigo_lancamento_omie` (opcional), `codigo_lancamento_integracao` (opcional), `account` (opcional)

Detalha uma conta a receber (ConsultarContaReceber).

### 10. `omie_create_receivable`
**Input**: `data`, `account` (opcional)

Lança (cria) uma conta a receber (IncluirContaReceber).

### 11. `omie_update_receivable`
**Input**: `data`, `account` (opcional)

Edita uma conta a receber existente (AlterarContaReceber).

### 12. `omie_settle_receivable`
**Input**: `data`, `account` (opcional)

Dá baixa (liquida/recebe) uma conta a receber (LancarRecebimento).

### 13. `omie_delete_receivable`
**Input**: `codigo_lancamento_omie` (opcional), `codigo_lancamento_integracao` (opcional), `account` (opcional)

APAGA (exclui em definitivo) uma conta a receber (ExcluirContaReceber).

### 14. `omie_list_financial_movements`
**Input**: `page` (opcional), `page_size` (opcional), `filters` (opcional), `account` (opcional)

Lista movimentos financeiros — lançamentos/baixas de contas a pagar, a receber e conta corrente (ListarMovimentos).

### 15. `omie_list_checking_accounts`
**Input**: `page` (opcional), `page_size` (opcional), `filters` (opcional), `account` (opcional)

Lista as contas correntes (bancos/caixa) cadastradas na empresa (ListarContasCorrentes).

### 16. `omie_get_checking_account_balance`
**Input**: `conta` (opcional), `nCodCC` (opcional), `cCodCCInt` (opcional), `data_inicial` (opcional), `data_final` (opcional), `incluir_movimentos` (opcional), `account` (opcional)

EXTRATO BANCÁRIO e SALDO ATUAL de uma conta corrente (ListarExtrato).

### 17. `omie_create_checking_account`
**Input**: `data`, `account` (opcional)

Cria uma conta corrente (banco/caixa/cartão) na empresa (IncluirContaCorrente).

### 18. `omie_update_checking_account`
**Input**: `data`, `account` (opcional)

Edita uma conta corrente existente (AlterarContaCorrente).

### 19. `omie_delete_checking_account_entry`
**Input**: `nCodLanc` (opcional), `cCodIntLanc` (opcional), `account` (opcional)

APAGA/estorna um LANÇAMENTO de conta corrente (ExcluirLancCC) — movimentos da conta corrente como transferências, aplicações, resgates e tarifas, diferente de conta a pagar/receber (use omie_delete_payable/omie_delete…

### 20. `omie_list_customers`
**Input**: `page` (opcional), `page_size` (opcional), `filters` (opcional), `account` (opcional)

Lista clientes/fornecedores/transportadoras (ListarClientes).

### 21. `omie_get_customer`
**Input**: `codigo_cliente_omie` (opcional), `codigo_cliente_integracao` (opcional), `account` (opcional)

Detalha um cliente/fornecedor (ConsultarCliente).

### 22. `omie_create_customer`
**Input**: `data`, `account` (opcional)

Cadastra um cliente ou fornecedor (IncluirCliente).

### 23. `omie_update_customer`
**Input**: `data`, `account` (opcional)

Edita um cliente/fornecedor existente (AlterarCliente).

### 24. `omie_list_categories`
**Input**: `page` (opcional), `page_size` (opcional), `filters` (opcional), `account` (opcional)

Lista as categorias / plano de contas da empresa (ListarCategorias).

### 25. `omie_list_departments`
**Input**: `page` (opcional), `page_size` (opcional), `filters` (opcional), `account` (opcional)

Lista os departamentos / centros de custo da empresa (ListarDepartamentos).

### 26. `omie_list_projects`
**Input**: `page` (opcional), `page_size` (opcional), `filters` (opcional), `account` (opcional)

Lista os projetos da empresa (ListarProjetos).

### 27. `omie_list_document_types`
**Input**: `codigo` (opcional), `account` (opcional)

Lista os tipos de documento (dinheiro, boleto, cartão, transferência etc.) — PesquisarTipoDocumento.

### 28. `omie_list_invoices`
**Input**: `page` (opcional), `page_size` (opcional), `filters` (opcional), `account` (opcional)

Lista notas fiscais (NF-e) emitidas (ListarNF).

### 29. `omie_transfer_between_accounts`
**Input**: `conta_origem`, `conta_destino`, `valor`, `data` (opcional), `observacao` (opcional), `tipo_documento` (opcional), `categoria` (opcional), `codigo_integracao` (opcional), `account` (opcional)

TRANSFERE dinheiro entre DUAS contas correntes da própria empresa (IncluirLancCC com bloco `transferencia`).

### 30. `omie_create_checking_account_entry`
**Input**: `data`, `account` (opcional)

Cria um LANÇAMENTO avulso de conta corrente (IncluirLancCC): tarifa, rendimento, aplicação, resgate, ajuste.

### 31. `omie_update_checking_account_entry`
**Input**: `data`, `account` (opcional)

Edita um lançamento de conta corrente (AlterarLancCC).

### 32. `omie_get_checking_account_entry`
**Input**: `nCodLanc` (opcional), `cCodIntLanc` (opcional), `account` (opcional)

Detalha um lançamento de conta corrente (ConsultaLancCC).

### 33. `omie_list_checking_account_entries`
**Input**: `page` (opcional), `page_size` (opcional), `filters` (opcional), `account` (opcional)

Lista lançamentos de conta corrente (ListarLancCC).

### 34. `omie_cancel_payment`
**Input**: `codigo_baixa` (opcional), `codigo_baixa_integracao` (opcional), `account` (opcional)

CANCELA a baixa (o pagamento) de uma conta a pagar — CancelarPagamento.

### 35. `omie_cancel_receipt`
**Input**: `codigo_baixa` (opcional), `codigo_baixa_integracao` (opcional), `account` (opcional)

CANCELA a baixa (o recebimento) de uma conta a receber — CancelarRecebimento.

### 36. `omie_reconcile_receipt`
**Input**: `codigo_baixa` (opcional), `codigo_baixa_integracao` (opcional), `account` (opcional)

Marca a baixa de um recebimento como CONCILIADA (ConciliarRecebimento).

### 37. `omie_unreconcile_receipt`
**Input**: `codigo_baixa` (opcional), `codigo_baixa_integracao` (opcional), `account` (opcional)

Desfaz a conciliação de uma baixa de recebimento (DesconciliarRecebimento).

### 38. `omie_upsert_payables_batch`
**Input**: `data`, `account` (opcional)

Cria OU atualiza VÁRIAS contas a pagar numa chamada (UpsertContaPagarPorLote).

### 39. `omie_upsert_receivables_batch`
**Input**: `data`, `account` (opcional)

Cria OU atualiza VÁRIAS contas a receber numa chamada (UpsertContaReceberPorLote).

### 40. `omie_upload_attachment`
**Input**: `tabela`, `id`, `file_url` (opcional), `file_base64` (opcional), `upload_id` (opcional), `file_path` (opcional), `upload_code` (opcional), `file_name` (opcional), `codigo_integracao` (opcional), `account` (opcional), `ids` (opcional), `upload_ids` (opcional)

Anexa um arquivo (comprovante, boleto, NF em PDF/PNG…) a um documento da Omie — IncluirAnexo.

### 41. `omie_list_attachments`
**Input**: `tabela`, `id`, `page` (opcional), `page_size` (opcional), `filters` (opcional), `account` (opcional), `ids` (opcional)

Lista os anexos de um documento (ListarAnexo).

### 42. `omie_get_attachment`
**Input**: `tabela`, `id`, `id_anexo` (opcional), `codigo_integracao` (opcional), `file_name` (opcional), `account` (opcional), `ids` (opcional)

Devolve o LINK DE DOWNLOAD de um anexo (ObterAnexo) — `cLinkDownload`, válido até `dDtExpiracao`.

### 43. `omie_delete_attachment`
**Input**: `tabela`, `id`, `id_anexo` (opcional), `codigo_integracao` (opcional), `file_name` (opcional), `account` (opcional), `ids` (opcional)

Remove um anexo de um documento (ExcluirAnexo).

### 44. `omie_lancar`
**Input**: `tipo`, `fornecedor`, `categoria`, `conta_corrente`, `valor`, `vencimento`, `data_previsao` (opcional), `numero_documento` (opcional), `observacao` (opcional), `codigo_lancamento_integracao` (opcional), `account` (opcional)

Atalho: lança uma conta a PAGAR ou a RECEBER em UMA chamada, resolvendo os códigos por NOME no servidor (fornecedor/cliente, categoria e conta corrente).

## Prompts de exemplo

```
Cadastre o fornecedor Acme Ltda, CNPJ 12.345.678/0001-90
Lance uma conta a pagar de R$ 500 pro fornecedor X vencendo dia 30
Dê baixa na conta a receber do cliente Y, recebida hoje na conta do Itaú
Quais movimentos financeiros foram baixados nos últimos 7 dias? (pra conciliar com o banco)
Anexe este comprovante na conta a pagar que acabei de lançar
Transfira R$ 5.000 da conta do Itaú para o Bradesco
Cancele a baixa daquele pagamento, lancei no banco errado
```
