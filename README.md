# Surf · Portal de Consulta

Front estático (um arquivo, `index.html`) do portal de consulta de risco da **Surf**, powered by Acanto.

- **Login:** Supabase (mesmo do Cadastro).
- **API:** `https://acanto-slice2.onrender.com` (serviço acanto-slice2 / Cadastro).
- **Pesquisas:** Pessoa (CPF), Empresa (CNPJ), Biometria + Relatório de consumo.
- Não toca a plataforma da GR nem o portal do Cadastro — é separado.

## Deploy (Render Static Site)
1. Render → New → Static Site → conectar este repo.
2. Build Command: *(vazio)* · Publish Directory: `.`
3. Testar pela URL `*.onrender.com`.
4. CORS: no serviço `acanto-slice2` → Environment → `CORS_ORIGIN` += `https://surf.onmoove.com.br,https://<url-do-static>.onrender.com`
5. Domínio: Settings → Custom Domains → `surf.onmoove.com.br` → criar CNAME no DNS do onmoove.

## Criar acesso da Surf (no Cadastro)
No Shell do Render do `acanto-slice2`:
```
node criar-surf.js teste.surf@acantogr.com.br      # teste
node criar-surf.js yon@surftelecom.com.br           # real (após teste de isolamento)
```
Preços já definidos: motorista R$15 · empresa R$35 · TJ R$5 · biometria R$8. Pós-pago (faturamento mensal).
