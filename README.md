# Omie

### Omie para Claude, ChatGPT e agentes de IA

Gestão financeira e contábil na Omie (líder de ERP em nuvem no Brasil), contas a pagar/receber, movimentos financeiros, conciliação, contas correntes, clientes/fornecedores e NF-e, via API oficial JSON (app.omie.com.br). Lê e também lança e edita contas a pagar e a receber, e anexa comprovantes e documentos aos lançamentos. Pareia com o Banco MCP pra conciliar banco × gestão. Autenticação por app_key + app_secret (gerados na conta Omie, em Configurações → Geral → API).

- 📊 **44 ferramentas**
- ✏️ **Leitura e escrita**
- 💬 **Funciona com qualquer cliente MCP**: Claude Desktop, Cursor, VS Code, Cline, Continue
- 🔑 **Login via magic-link (sem senha)**

[English version](README.en.md) · [Documentação completa](docs/) · [Skill pra agentes](skills/)

---

## Instalar em 1 clique

### Claude (Web e Desktop)

A Anthropic unificou a instalação de MCPs em `claude.ai/customize/connectors`. **O mesmo link serve pra Claude Web e Claude Desktop** (basta estar logado):

[➕ Abrir no Claude e conectar](https://claude.ai/new?modal=add-custom-connector#settings/customize-connectors)

**Manual** (se o deeplink não abrir): [claude.ai/customize/connectors](https://claude.ai/customize/connectors?surface=cowork) → **+** → **Adicionar conector personalizado** → cole **Nome** `Omie` e **URL** `https://api.mcp.ai/p_omie`.

### Cursor

[➕ Instalar Omie no Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=omie&config=eyJ1cmwiOiJodHRwczovL2FwaS5tY3AuYWkvcF9vbWllIn0=)

### VS Code (Copilot Chat)

[➕ Instalar Omie no VS Code](vscode:mcp/install?name=omie&config=%7B%22type%22%3A%22http%22%2C%22url%22%3A%22https%3A%2F%2Fapi.mcp.ai%2Fp_omie%22%7D)

### ChatGPT, Manus, OpenClaw e mais 40+ clientes

Funciona em qualquer cliente MCP que suporte **MCP over HTTP**. A URL do servidor é sempre:

```
https://api.mcp.ai/p_omie
```

Detalhes por cliente: [INSTALL.md](INSTALL.md).

---

## Exemplos de uso

```
Cadastre o fornecedor Acme Ltda, CNPJ 12.345.678/0001-90
Lance uma conta a pagar de R$ 500 pro fornecedor X vencendo dia 30
Dê baixa na conta a receber do cliente Y, recebida hoje na conta do Itaú
Quais movimentos financeiros foram baixados nos últimos 7 dias? (pra conciliar com o banco)
Anexe este comprovante na conta a pagar que acabei de lançar
Transfira R$ 5.000 da conta do Itaú para o Bradesco
Cancele a baixa daquele pagamento, lancei no banco errado
```

---

## 44 ferramentas disponíveis

| Tool | Descrição |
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

Detalhe de cada tool: [docs/ferramentas.md](docs/ferramentas.md)

---

## Preços

Planos a partir do tier grátis. Veja [docs/precos.md](docs/precos.md).

---

## Privacidade & LGPD

- **Sub-processadores**: Omie, o LLM host que você escolher (Claude, ChatGPT, Cursor, agente próprio). Lista completa em [docs/privacidade-lgpd.md](docs/privacidade-lgpd.md).
- Os dados retornados pelas tools são enviados ao **LLM host que você escolher**, sub-processador fora do nosso controle. Recomendamos planos com opt-out de treinamento.

---

## Perguntas frequentes

**O servidor é open source?**
O servidor é proprietário (hosted). Este repositório é o wrapper público com manifestos, docs e skills — tudo MIT.

**Posso usar com agente próprio (não Claude/Cursor)?**
Sim — qualquer cliente que suporte MCP over HTTP. URL: `https://api.mcp.ai/p_omie`.


---

## Suporte

- 📧 [omie@mcp.ai](mailto:omie@mcp.ai)
- 🐛 [GitHub Issues](https://github.com/mcp-dir/omie-mcp/issues)
- 📄 [docs/](docs/)

---

## Licença

MIT — veja [LICENSE](LICENSE). O servidor MCP em `api.mcp.ai/p_omie` é proprietário (hosted); este repositório (manifestos, docs, skills) é MIT.
