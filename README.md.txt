# 📊 Análise de Desempenho e Recomendação Estratégica - Alura Store Brasil

## 🎯 Objetivo do Projeto

Este projeto consiste em uma análise exploratória de dados de vendas de quatro filiais da Alura Store Brasil (Loja 1, Loja 2, Loja 3 e Loja 4). O objetivo principal é avaliar o desempenho de cada loja com base em métricas financeiras, operacionais e de satisfação do cliente para, finalmente, fornecer uma **recomendação estratégica** sobre qual filial deve ser vendida ao Sr. João.

## 🛠️ Tecnologias e Dependências

O projeto foi desenvolvido em ambiente Python e utiliza as seguintes bibliotecas para manipulação, cálculo e visualização de dados:

  * **Pandas:** Para manipulação e análise estruturada dos dados (DataFrames).
  * **Matplotlib:** Para a geração de gráficos de visualização, como o gráfico de pizza (faturamento percentual) e o gráfico de barras (avaliação média).

### Instalação das Dependências

Para rodar o notebook localmente, você precisa ter o Python instalado e instalar as bibliotecas necessárias via `pip`:

```bash
pip install pandas matplotlib
```

## ⚙️ Como Executar o Projeto

O projeto é executado inteiramente a partir do notebook **`AluraStoreBrasil (2).ipynb`**.

1.  **Abra o Notebook:** Carregue o arquivo `AluraStoreBrasil (2).ipynb` em um ambiente Jupyter (como JupyterLab ou Google Colab).
2.  **Execução Sequencial:** Execute as células do notebook sequencialmente. O código está dividido em seções (`#1. Análise do faturamento`, `#2. Vendas por Categoria`, etc.).
3.  **Visualização:** A execução irá gerar as métricas e os gráficos (pizza e barras) que subsidiaram o relatório final.

## 📝 Relatório e Conclusão Estratégica

O relatório final está contido na seção final do notebook, mas a conclusão principal é destacada abaixo para comunicação imediata:

### Resumo da Análise

| Métrica | Loja 1 | Loja 4 | Observação |
| :--- | :--- | :--- | :--- |
| **Faturamento Total** | R$ 1.534.509,12 (Líder) | **R$ 1.384.497,58 (Pior)\*\* | Foco na escala: Loja 4 é a de menor porte financeiro. |
| **Avaliação Média** | 3.98 pts (Pior) | 4.00 pts | Problemas de Serviço (L1) podem ser corrigidos. |
| **Frete Médio** | R$ 34,69 (Mais caro) | **R$ 31,28 (Mais barato)\*\* | Frete baixo não impulsionou o faturamento da L4. |
| **Produto Menos Vendido** | Celular ABXY | **Guitarra** | Itens de nicho/baixo desempenho que impactam o volume. |

### Recomendação Final

A loja recomendada para venda é a **Loja 4**.

**Justificativa:**

Apesar de a Loja 1 apresentar os piores indicadores de serviço (menor avaliação e frete mais caro), ela é a **líder em faturamento** e seu problema é de natureza **operacional**. Tais problemas (logística e serviço ao cliente) podem ser corrigidos com investimentos e foco gerencial, preservando a principal fonte de receita do negócio.

A **Loja 4** é a filial de **menor porte financeiro**, com o faturamento total mais baixo. A dificuldade em gerar volume de vendas, mesmo com um frete competitivo, sugere um problema mais profundo de posicionamento ou demanda. A venda da Loja 4 é a decisão mais prudente para o Sr. João, permitindo-lhe consolidar o capital e focar nas melhorias da Loja 1, alavancando seu alto potencial de receita.

## 🐛 Possíveis Problemas e Soluções

| Problema | Causa Provável | Solução |
| :--- | :--- | :--- |
| **Erro de leitura da URL** | Falha na conexão com a internet ou alteração nos links dos arquivos CSV. | Verifique sua conexão. Caso a URL tenha mudado, localize os novos links ou baixe os arquivos CSV localmente e use o caminho do arquivo (`pd.read_csv('loja_1.csv')`). |
| **Gráfico não aparece** | Falta de importação do Matplotlib ou a célula `plt.show()` não foi executada. | Certifique-se de que `import matplotlib.pyplot as plt` foi executado e que `plt.show()` está presente após a criação do gráfico. |
| **Erro de `groupby`** | Nomes de colunas digitados incorretamente (ex: `Produto` vs ` Produto  `). | Verifique a ortografia exata das colunas usando `loja.columns` e corrija no código. |
