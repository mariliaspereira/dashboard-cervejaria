

# Dashboard: Planejamento de Produção — Cervejaria (Power BI)

Projeto: dashboard em Power BI para analisar produção, estoque e shelf life (SKU) — desenvolvido como exercício para portfólio.
*Primeiro projeto em Power BI, criado como parte do processo de aprendizado em análise de dados. *

---

## Arquivos do repositório

- `projeto/Dashboard.pbix` — arquivo Power BI (versão desktop)
- `dados/dados_cervejaria.csv` — dados usados no exercício
- `tema_cervejaria.json` — tema de cores (aplicar em Exibição → Temas)
- `imagens/` — capturas de tela do dashboard

---

## Screenshot do dashboard

![Screenshot do dashboard](imagens/screenshot1.png)

---

## Descrição do dashboard

Este dashboard traz:
- **KPIs**: Produção Planejada (Total), Produção Realizada (Total), Estoque Total, Acurácia (%)
- **Produção Planejada** (por mês e SKU)
- **Estoque por SKU** 
- **Shelf Life (dias restantes) por SKU**
---

## KPIs e medidas principais (DAX usadas)
- `Producao_Planejada_Total = SUM(dados_cervejaria[Producao_Planejada])`
- `Producao_Realizada_Total = SUM(dados_cervejaria[Producao_Realizada])`
- `Estoque_Total = SUM(dados_cervejaria[Estoque_Atual])`
- `Acuracia = DIVIDE([Producao_Realizada_Total],[Producao_Planejada_Total],0)`

---

## Observações e próximos passos sugeridos

- Adicionar formatação condicional com cores no estoque.
- Ordenar Shelf Life por prioridade
- Criar mais meses de dados para simular sazonalidade.  
- Adicionar cálculo de `Cobertura_Dias` (estoque / consumo diário).  
