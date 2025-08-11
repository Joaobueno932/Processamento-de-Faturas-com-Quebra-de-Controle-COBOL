# Processamento de Faturas com Quebra de Controle – COBOL

## Visão Geral

Este projeto processa um arquivo de faturas usando a técnica de **quebra de controle** (control break), muito comum em sistemas legados.
O programa lê itens de faturas ordenados por cliente, calcula totais por cliente e um total geral, e gera um relatório formatado com detalhes e sumários.

## Funcionalidades

* **Leitura de faturas** de `INVOICES.DAT`
* **Detecção de quebra por cliente** para totalizar valores
* **Cálculo de totais** por item, por cliente e geral
* **Relatório formatado** (`INVOICE_REPORT.RPT`) com:

  * Cabeçalho com título, página e data
  * Lista de itens (ID cliente, nº fatura, código item, quantidade, preço unitário, total do item)
  * Sumário por cliente
  * Total geral
* **Paginação automática** para manter a legibilidade

## Estrutura de Arquivos

* `INVOICE.COB` – Código-fonte do programa
* `INVOICES.DAT` – Arquivo de entrada ordenado por ID do cliente
* `INVOICE_REPORT.RPT` – Relatório final

## Formato de `INVOICES.DAT`

* Posições 1–5: ID do Cliente
* Posições 6–13: Número da Fatura
* Posições 14–23: Código do Item
* Posições 24–26: Quantidade
* Posições 27–31: Preço Unitário (2 casas decimais implícitas, ex.: 1000 = 10,00)

## Como Executar

**Pré-requisito:** compilador COBOL (ex.: GnuCOBOL)

1. Acesse a pasta do projeto:

   ```bash
   cd cobol_projects/invoice_processing_control_break
   ```
2. Crie o `INVOICES.DAT` no formato acima (ordenado por ID do cliente).
3. Compile:

   ```bash
   cobc -x INVOICE.COB
   ```
4. Execute:

   ```bash
   ./INVOICE
   ```
5. Confira:

   * `INVOICE_REPORT.RPT`

## Habilidades demonstradas

* Processamento de arquivos sequenciais ordenados
* Implementação de **control break** para sumários por grupo
* Relatórios hierárquicos com totais por cliente e geral
* Cálculos financeiros
* Formatação de valores e paginação
* Controle de fluxo com `IF` e `PERFORM`
