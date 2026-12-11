# Dashboard Executivo – Vendas e Faturamento

> **Projeto de demonstração com dados fictícios.** Nomes e identificadores são inventados e não se referem a clientes ou empresas reais.

**Demo interativa:** https://thiagocamello.github.io/Dashboard-de-Vendas-e-Faturamento/

## O que é
Painel executivo em uma única página HTML para acompanhar vendas e a conversão em faturamento (vendido → emitido → faturado real), com filtros cruzados, funil, composição do retorno de cobrança e rankings (Top 10 pontos de venda e produtores).

## Principais recursos
- 11 filtros com busca e filtro cruzado (clique em barras, fatias e cartões)
- Cartões: valor total, faturado real, emitido, validada e pendente, com percentuais
- Medidor de conversão sobre o vendido
- Evolução por quinzena ou mês
- Funil, rosca e barras 100% empilhadas
- Aba de detalhamento (gráfico + tabela por campo) e aba "Sobre o projeto"
- Paleta acessível a daltonismo (azul, azul claro, laranja e cinza)

## Regras de negócio
- Cada linha da base é um título; o valor total é a soma de todas as linhas.
- Proposta = Nº da Proposta + Ponto de Venda (títulos e valor somados).
- **Emitido** = Boleto Registrado + Parcela Quitada · **Faturado real** = Parcela Quitada · **Conversão** = Faturado real ÷ Valor total.

## Como abrir
Baixe o `index.html` e abra no navegador. Não precisa instalar nada nem de internet.

## Como foi feito
Excel (preparação e validação), HTML/CSS/JavaScript e apoio de IA na geração do código. Regras de negócio, validação dos números e cuidados com proteção de dados definidos pelo autor.

## Autor
**Thiago Camello** · Product Manager / Product Owner · [LinkedIn](https://www.linkedin.com/in/thiagocamello/)
