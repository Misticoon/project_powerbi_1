# 📊 Relatório de Vendas e Lucro com Power BI

Projeto feito durante a **Formação Power BI Analyst** da [DIO](https://www.dio.me/), no desafio de projeto do módulo *Criando um Relatório de Vendas Elegante com Power BI*.

É um relatório simples e interativo, de duas páginas, criado para praticar visuais, layout, botões e navegação no Power BI.

## O que o relatório mostra

### Página 1: Sales Report

Visão geral das vendas, com:

- **Cartões** com vendas, unidades vendidas, descontos e custo (COGS)
- **Vendas por mês**, em gráfico de área
- **Vendas por segmento**, com botões para alternar entre barras e rosca
- **Vendas por produto**, em gráfico de barras
- **Vendas por país**, com botões para alternar entre mapa e treemap
- **Filtro de data** e um ícone de borracha para limpar a seleção

### Página 2: Report de Lucro Detalhado

Detalhamento do lucro, com:

- **Árvore de decomposição** por ano e país
- **Lucro por produto**, em gráfico de radar
- **Lucro por segmento**, em treemap
- **Lucro por trimestre**, em gráfico de cascata
- **Filtro por ano**, em botões

As setas no menu lateral levam de uma página à outra.

## Base de dados

O relatório usa a **Financial Sample**, base de exemplo da Microsoft com dados fictícios: 700 linhas de vendas entre setembro de 2013 e dezembro de 2014, em 5 países, 5 segmentos e 6 produtos.

| Indicador (total da base) | Valor |
| --- | ---: |
| Vendas | 118,7 milhões |
| Custo (COGS) | 101,8 milhões |
| Lucro | 16,9 milhões |
| Descontos | 9,2 milhões |
| Unidades vendidas | 1,1 milhão |

## Estrutura do repositório

```text
.
├── desafio_dio.pbix              # Relatório do projeto
├── Desafio de Projeto/
│   ├── Financial Sample.xlsx     # Base de dados
│   ├── relatorio_criativo.pbix   # Versão de referência do relatório
│   └── imagens/                  # Logo e ícones usados no layout
├── .gitignore
└── README.md
```

## Como abrir

1. Instale o [Power BI Desktop](https://www.microsoft.com/pt-br/power-platform/products/power-bi/desktop) (gratuito, para Windows).
2. Baixe o repositório em **Code > Download ZIP** ou clone:

   ```bash
   git clone https://github.com/Misticoon/project_powerbi_1.git
   ```

3. Abra o arquivo `desafio_dio.pbix`. Os dados já estão salvos nele.
4. Para usar os botões no Power BI Desktop, segure **Ctrl** e clique.

> **Para atualizar os dados:** o arquivo guarda o caminho do Excel no computador original. Vá em **Transformar dados > Configurações da fonte de dados > Alterar fonte** e selecione o `Financial Sample.xlsx` da sua cópia.

## O que foi praticado

- Importação de dados do Excel com Power Query
- Criação de visuais nativos e personalizados (Chiclet Slicer e Radar Chart)
- Indicadores (*bookmarks*) para alternar gráficos e limpar filtros
- Navegação entre páginas com botões
