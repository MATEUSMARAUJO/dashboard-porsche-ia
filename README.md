# Dashboard Porsche com Agentes de IA

Projeto da Aceleração AI Reports com Excel, GPT Agents e Claude Code (DIO).

**Dashboard publicada:** https://mateusmaraujo.github.io/dashboard-porsche-ia/

## Perguntas de negócio
1. Quais modelos mais vendem?
2. Quais estados concentram as vendas?
3. Como os clientes pagam?

Escolhi essas perguntas porque mostram produto, região e comportamento de pagamento, que são as três leituras mais úteis para decidir estoque, foco comercial e condições de venda. Também incluí receita por ano do modelo e indicadores de total de vendas, receita e ticket médio.

## Tratamento da base
A base original tinha 100 vendas com campos em formatos misturados. Usei a versão sanitizada: datas normalizadas (inválidas marcadas como INVALID), modelo padronizado, ano e preço convertidos para número, cidade/estado padronizados e método de pagamento em categorias controladas. Nomes de clientes e vendedores foram removidos da dashboard por compliance.

## Como foi construída
A estrutura foi definida a partir das perguntas de negócio e dos filtros (modelo, estado, ano e pagamento). A interface em HTML foi gerada com ajuda de IA e refinada em linguagem natural até os filtros e gráficos responderem às perguntas.

## Evidência
(Incluir print da dashboard e um exemplo de filtro aplicado.)
