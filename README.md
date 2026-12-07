# Cockpit Financeiro

**Sistema de inteligência e controle financeiro das operações.** Criado para 3 regionais e expandido para toda a operação nacional.

`Google Apps Script` `Google Sheets` `JavaScript` `HTML`

> Ferramenta de uso interno. Este repositório apresenta o case; código e dados da empresa não são publicados.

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
