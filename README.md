# Cockpit Financeiro

**Sistema de inteligência e controle financeiro das operações.** Criado para 3 regionais e expandido para toda a operação nacional.

![Apps Script](https://img.shields.io/badge/Google%20Apps%20Script-4285F4?logo=google&logoColor=white) ![Google Sheets](https://img.shields.io/badge/Google%20Sheets-34A853?logo=googlesheets&logoColor=white) ![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black) ![Chart.js](https://img.shields.io/badge/Chart.js-FF6384?logo=chartdotjs&logoColor=white)

### 🖥️ [Abrir a demo ao vivo](https://rodrigo-silva-data.github.io/cockpit-financeiro/) (dados fictícios)
Na demo dá para filtrar por regional, mês e categoria e navegar pelas abas Dashboard, Visão executiva, Fechamento (checklist e contas vencidas) e Lançamentos.

A lógica de dados por trás (ETL, modelo estrela, KPIs em SQL) está aberta no repositório [analise-custos-operacionais](https://github.com/rodrigo-silva-data/analise-custos-operacionais).

> A ferramenta real é de uso interno: código e dados da empresa não são publicados. A demo usa a mesma estrutura de telas com dados gerados no navegador.

---

## Problema
As informações financeiras estavam espalhadas entre lançamentos e controles paralelos. Faltava uma visão central para responder de forma rápida e confiável **onde o dinheiro da operação estava sendo consumido**: por regional, por categoria e por natureza do gasto. Isso limitava a identificação de desvios e de oportunidades de redução de custo.

## Solução
- **Base centralizada** com os lançamentos de despesas de todas as regionais
- **Atualização automática:** cada nota fiscal lançada no sistema alimenta os dashboards gerenciais na hora, sem consolidação manual
- **Lançamento segregado:** cada analista lança somente na própria regional
- **Fluxo de revisão:** o coordenador revisa e aprova o fechamento mensal
- **Análise por categoria:** terceirizadas, custos fixos, multas e taxas, despesas administrativas
- **Acompanhamento** da evolução das despesas e identificação de desvios por regional

## Arquitetura

```mermaid
flowchart LR
    A[Analistas regionais<br/>lançam NF e despesas] --> W[Web App<br/>Apps Script<br/>permissão por regional]
    W --> S[(Base central<br/>Google Sheets)]
    S --> D[Dashboards gerenciais<br/>atualização automática]
    W --> G[Coordenação<br/>revisão e aprovação mensal]
    D --> L[Liderança nacional]
```

## Evolução
| Fase | Escopo |
|---|---|
| 1 | 3 regionais (SP, MG e Centro-Oeste) |
| 2 | Adoção pela empresa e pedido de expansão |
| 3 | Estrutura padronizada para todas as regionais e visão nacional consolidada |

## Impacto
- Fim da dependência de consolidações manuais para acompanhar o financeiro
- Visibilidade de custos fixos, terceirizações, multas e taxas por regional
- Identificação mais rápida de desvios e oportunidades de economia
- Dados estruturados para planejamento orçamentário e decisões da liderança nacional

## Autor
Rodrigo Silva · [LinkedIn](https://www.linkedin.com/in/rodrigosilva-ops)
