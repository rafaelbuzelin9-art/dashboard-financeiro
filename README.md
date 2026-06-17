# Dashboard financeiro — instruções de deploy

Dashboard de fluxo de caixa editável. Os dados são lançados e atualizados
direto no próprio site (aba "Dados") e os indicadores recalculam na hora.
Não depende de planilha.

## Arquivo

- `index.html` — a ferramenta inteira (entrada de dados + dashboard). Arquivo
  único, sem build e sem backend.

## Como funciona

- Aba **Dashboard**: cards de indicadores (MRR, ARR, churn, runway, margem,
  ponto de equilíbrio, etc.) + gráfico mensal.
- Aba **Dados**: parâmetros, clientes recorrentes, projetos, despesas e
  investimentos — tudo editável. Ao alterar, os indicadores recalculam.
- As alterações são salvas automaticamente no navegador (localStorage).

## Deploy

Arquivo estático, sobe em qualquer host:

- **Vercel** — arrastar o arquivo no painel, ou rodar `vercel` na pasta. Como é
  `index.html`, sobe na raiz sem configuração.
- **Netlify** — arrastar a pasta em https://app.netlify.com/drop
- **GitHub Pages** — commitar o arquivo e ativar o Pages no repositório.

## Dependências

Carrega duas bibliotecas via CDN (precisa de internet ao abrir):
Chart.js (gráfico) e SheetJS (exportar .xlsx), ambas de cdnjs.cloudflare.com.

## Persistência (importante)

- Os dados ficam salvos **no navegador e no dispositivo** em que foram lançados.
  Trocou de navegador/computador ou limpou o cache → não aparecem lá.
- Use o botão **Backup (.json)** para guardar uma cópia, e **Restaurar backup**
  para recarregar.
- Para dados que persistem em qualquer dispositivo (e em equipe), o passo
  seguinte é ligar a um banco (ex.: Supabase) — aí some essa limitação.

## Botões da aba Dados

- **Exportar .xlsx** — gera uma planilha com os dados e indicadores (útil para
  contador/registro).
- **Backup (.json)** / **Restaurar backup** — cópia de segurança dos dados.
- **Restaurar exemplo** — volta aos dados de demonstração.
