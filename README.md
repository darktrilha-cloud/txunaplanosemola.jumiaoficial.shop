# Plateday Moçambique

Site estático em português (Moçambique) do **Diário de Calorias de 30 Dias**, pronto para hospedagem no **GitHub** e **Cloudflare Pages** (sem passo de *build* e sem Vercel).

Tudo foi consolidado em apenas **2 ficheiros principais** na raiz (sem subpastas):

- `index.html` — Página principal completa com CSS, JavaScript, ícone (favicon), calculadora `kJ ↔ kcal`, amostra imprimível **Dia 01** (SVG vectorial) e todas as 8 páginas legais/apoio integradas por âncoras (`#termos`, `#privacidade`, `#cookies`, `#reembolsos`, `#entrega`, `#licenca`, `#aviso-de-saude`, `#suporte`).
- `journal.jpg` — Imagem de capa do diário em português.
- `_headers` — Cabeçalhos de segurança e cache para o Cloudflare Pages.

## Publicar no GitHub + Cloudflare Pages

1. Crie um repositório no [GitHub](https://github.com) e carregue estes ficheiros para a branch `main`.
2. No painel da [Cloudflare](https://dash.cloudflare.com), vá a **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
3. Escolha o repositório e configure:
   - **Framework preset**: `None`
   - **Build command**: *(em branco)*
   - **Build output directory**: `/`
4. Clique em **Save and Deploy**.

## Antes de abrir vendas

- Pesquise por `549 MT` em `index.html` caso queira alterar o preço.
- Actualize os dados legais do vendedor e contacto nas secções `#suporte` e `#privacidade` dentro de `index.html`.
- Integre o meio de pagamento (ex.: **M-Pesa**, **e-Mola** ou cartão) e o link de entrega do PDF completo.
