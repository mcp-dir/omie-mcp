# Omie

### Omie for Claude, ChatGPT and AI agents

Financial & accounting management on Omie (Brazil's leading cloud ERP), payables/receivables, financial movements, reconciliation, bank accounts, customers/suppliers and NF-e invoices, via the official JSON API (app.omie.com.br). Reads and also creates and edits payables and receivables, and attaches receipts and documents to entries. Pairs with the Banco MCP for bank-vs-ledger reconciliation. Auth via app_key + app_secret (generated in the Omie account, Settings → General → API).

- 📊 **44 tools**
- ✏️ **Read and write**
- 💬 **Works with any MCP client**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Magic-link login (no password)**

[Versão em português](README.md) · [Full docs (PT-BR)](docs/) · [Agent skill](skills/)

---

## One-click install

### Claude (Web and Desktop)

Anthropic unified MCP installation at `claude.ai/customize/connectors`. **The same link works for Claude Web and Claude Desktop** (just be logged in):

[➕ Open in Claude and connect](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (if the deeplink does not open): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Add custom connector** → paste **Name** `Omie` and **URL** `https://api.mcp.ai/p_omie`.

### Cursor

[➕ Install Omie in Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=omie&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9vbWllIn0=)

### VS Code (Copilot Chat)

[➕ Install Omie in VS Code](vscode:mcp/install?name=omie&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_omie%22%7D)

### ChatGPT, Manus, OpenClaw and 40+ other clients

Works with any MCP client that speaks **MCP over HTTP**. The server URL is always:

```
https://api.mcp.ai/p_omie
```

Per-client details: [INSTALL.md](INSTALL.md).

---

## Example prompts

```
Register the supplier Acme Ltda, CNPJ 12.345.678/0001-90
Create a R$500 payable for supplier X due on the 30th
Settle customer Y's receivable, received today in the Itaú account
Which financial movements were settled in the last 7 days? (to reconcile with the bank)
Attach this receipt to the payable I just created
Transfer R$5,000 from the Itaú account to Bradesco
Cancel that payment settlement, I booked it to the wrong bank
```

---

## 44 tools available

| Tool | Description |
|---|---|
| `omie_list_accounts` | Lista as empresas (CNPJ) Omie conectadas a este install — id, label. |
| `omie_list_payables` | Lista contas a pagar (ListarContasPagar). |
| `omie_get_payable` | Detalha uma conta a pagar (ConsultarContaPagar). |
| `omie_create_payable` | Lança (cria) uma conta a pagar (IncluirContaPagar). |
| `omie_update_payable` | Edita uma conta a pagar existente (AlterarContaPagar). |
| `omie_settle_payable` | Dá baixa (liquida/paga) uma conta a pagar (LancarPagamento). |
| `omie_delete_payable` | APAGA (exclui em definitivo) uma conta a pagar (ExcluirContaPagar). |
| `omie_list_receivables` | Lista contas a receber (ListarContasReceber). |
| `omie_get_receivable` | Detalha uma conta a receber (ConsultarContaReceber). |
| `omie_create_receivable` | Lança (cria) uma conta a receber (IncluirContaReceber). |
| `omie_update_receivable` | Edita uma conta a receber existente (AlterarContaReceber). |
| `omie_settle_receivable` | Dá baixa (liquida/recebe) uma conta a receber (LancarRecebimento). |
| `omie_delete_receivable` | APAGA (exclui em definitivo) uma conta a receber (ExcluirContaReceber). |
| `omie_list_financial_movements` | Lista movimentos financeiros — lançamentos/baixas de contas a pagar, a receber e conta corrente (ListarMovimentos). |
| `omie_list_checking_accounts` | Lista as contas correntes (bancos/caixa) cadastradas na empresa (ListarContasCorrentes). |
| `omie_get_checking_account_balance` | EXTRATO BANCÁRIO e SALDO ATUAL de uma conta corrente (ListarExtrato). |
| `omie_create_checking_account` | Cria uma conta corrente (banco/caixa/cartão) na empresa (IncluirContaCorrente). |
| `omie_update_checking_account` | Edita uma conta corrente existente (AlterarContaCorrente). |
| `omie_delete_checking_account_entry` | APAGA/estorna um LANÇAMENTO de conta corrente (ExcluirLancCC) — movimentos da conta corrente como transferências, aplicações, resgates e tarifas, diferente de conta a pagar/receber (use omie_delete_payable/omie_delete… |
| `omie_list_customers` | Lista clientes/fornecedores/transportadoras (ListarClientes). |
| `omie_get_customer` | Detalha um cliente/fornecedor (ConsultarCliente). |
| `omie_create_customer` | Cadastra um cliente ou fornecedor (IncluirCliente). |
| `omie_update_customer` | Edita um cliente/fornecedor existente (AlterarCliente). |
| `omie_list_categories` | Lista as categorias / plano de contas da empresa (ListarCategorias). |
| `omie_list_departments` | Lista os departamentos / centros de custo da empresa (ListarDepartamentos). |
| `omie_list_projects` | Lista os projetos da empresa (ListarProjetos). |
| `omie_list_document_types` | Lista os tipos de documento (dinheiro, boleto, cartão, transferência etc.) — PesquisarTipoDocumento. |
| `omie_list_invoices` | Lista notas fiscais (NF-e) emitidas (ListarNF). |
| `omie_transfer_between_accounts` | TRANSFERE dinheiro entre DUAS contas correntes da própria empresa (IncluirLancCC com bloco `transferencia`). |
| `omie_create_checking_account_entry` | Cria um LANÇAMENTO avulso de conta corrente (IncluirLancCC): tarifa, rendimento, aplicação, resgate, ajuste. |
| `omie_update_checking_account_entry` | Edita um lançamento de conta corrente (AlterarLancCC). |
| `omie_get_checking_account_entry` | Detalha um lançamento de conta corrente (ConsultaLancCC). |
| `omie_list_checking_account_entries` | Lista lançamentos de conta corrente (ListarLancCC). |
| `omie_cancel_payment` | CANCELA a baixa (o pagamento) de uma conta a pagar — CancelarPagamento. |
| `omie_cancel_receipt` | CANCELA a baixa (o recebimento) de uma conta a receber — CancelarRecebimento. |
| `omie_reconcile_receipt` | Marca a baixa de um recebimento como CONCILIADA (ConciliarRecebimento). |
| `omie_unreconcile_receipt` | Desfaz a conciliação de uma baixa de recebimento (DesconciliarRecebimento). |
| `omie_upsert_payables_batch` | Cria OU atualiza VÁRIAS contas a pagar numa chamada (UpsertContaPagarPorLote). |
| `omie_upsert_receivables_batch` | Cria OU atualiza VÁRIAS contas a receber numa chamada (UpsertContaReceberPorLote). |
| `omie_upload_attachment` | Anexa um arquivo (comprovante, boleto, NF em PDF/PNG…) a um documento da Omie — IncluirAnexo. |
| `omie_list_attachments` | Lista os anexos de um documento (ListarAnexo). |
| `omie_get_attachment` | Devolve o LINK DE DOWNLOAD de um anexo (ObterAnexo) — `cLinkDownload`, válido até `dDtExpiracao`. |
| `omie_delete_attachment` | Remove um anexo de um documento (ExcluirAnexo). |
| `omie_lancar` | Atalho: lança uma conta a PAGAR ou a RECEBER em UMA chamada, resolvendo os códigos por NOME no servidor (fornecedor/cliente, categoria e conta corrente). |

Details for each tool: [docs/ferramentas.md](docs/ferramentas.md) (PT-BR)

---

## Pricing

Plans start at a free tier. See [docs/precos.md](docs/precos.md) (PT-BR).

---

## Privacy & data protection

- **Sub-processors**: Omie, the LLM host you choose (Claude, ChatGPT, Cursor, your own agent). Full list in [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Data returned by the tools is sent to **the LLM host you choose**, a sub-processor outside our control. We recommend plans with training opt-out.

---

## FAQ

**Is the server open source?**
The server is proprietary (hosted). This repository is the public wrapper with manifests, docs and skills, all MIT.

**Can I use it with my own agent (not Claude/Cursor)?**
Yes, any client that speaks MCP over HTTP. URL: `https://api.mcp.ai/p_omie`.


---

## Support

- 📧 [omie@mcp.ai](mailto:omie@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/omie-mcp/issues)
- 📄 [docs/](docs/)

---

## License

MIT — see [LICENSE](LICENSE). The MCP server at `api.mcp.ai/p_omie` is proprietary (hosted); this repo (manifests, docs, skills) is MIT.
