# Segmentação de Clientes com Aprendizado Não Supervisionado

## Sobre o projeto

Este projeto apresenta uma análise de segmentação de clientes utilizando técnicas de aprendizado não supervisionado aplicadas a dados reais de e-commerce.

O objetivo é identificar diferentes padrões de comportamento de compra, comparar algoritmos de clusterização e transformar os resultados em insights e recomendações de negócio.

O projeto foi desenvolvido como atividade prática da disciplina de aprendizado não supervisionado.

---

## Objetivo

Desenvolver uma solução completa de segmentação de clientes utilizando técnicas de clustering, avaliando diferentes algoritmos e métricas de validação.

A análise busca:

- identificar grupos de clientes com comportamentos semelhantes;
- comparar diferentes algoritmos de clusterização;
- determinar a configuração mais adequada para a segmentação;
- visualizar e interpretar os clusters;
- identificar segmentos de maior valor e possíveis riscos;
- propor estratégias de negócio baseadas nos resultados.

---

## Dataset

Foi utilizado o **Online Retail Dataset**, disponibilizado pelo UCI Machine Learning Repository.

O conjunto de dados contém transações de um e-commerce realizadas entre dezembro de 2010 e dezembro de 2011.

Principais variáveis originais:

- `InvoiceNo`
- `StockCode`
- `Description`
- `Quantity`
- `InvoiceDate`
- `UnitPrice`
- `CustomerID`
- `Country`

Fonte:

https://archive.ics.uci.edu/dataset/352/online+retail

O arquivo original do dataset não é incluído neste repositório. Para reproduzir a análise, faça o download do dataset a partir da fonte oficial.

---

## Metodologia

O processo de análise foi dividido nas seguintes etapas:

1. carregamento e exploração dos dados;
2. tratamento de valores ausentes;
3. remoção de cancelamentos e registros inválidos;
4. criação de variáveis comportamentais por cliente;
5. transformação logarítmica (`log1p`) para redução da assimetria;
6. padronização das variáveis com `StandardScaler`;
7. aplicação e comparação dos algoritmos de clustering;
8. seleção do modelo final;
9. redução dimensional utilizando PCA;
10. análise dos perfis dos clusters;
11. criação de visualizações;
12. elaboração das recomendações de negócio.

As seis variáveis utilizadas na segmentação foram:

- `Recency`
- `Frequency`
- `Monetary`
- `AvgOrderValue`
- `TotalQuantity`
- `UniqueProducts`

---

## Algoritmos avaliados

Foram avaliados três algoritmos:

### K-Means

A quantidade de clusters foi analisada utilizando:

- Elbow Method;
- Silhouette Score;
- Davies-Bouldin Index;
- Calinski-Harabasz Index;
- análise de estabilidade.

### Clustering Hierárquico

Foram avaliados diferentes métodos de linkage:

- Ward;
- Complete;
- Average.

Também foram utilizados dendrogramas para análise da estrutura hierárquica e definição do corte da árvore.

### DBSCAN

Foram avaliados diferentes valores de `eps` e `min_samples`, utilizando K-Distance Graph e métricas de validação.

Também foi analisada a proporção de pontos classificados como ruído.

---

## Resultados

A configuração selecionada como modelo final foi:

**Clustering Hierárquico — Average linkage — 2 clusters**

O modelo apresentou:

- **Silhouette Score:** 0,6584
- **Davies-Bouldin Index:** 0,4984

A comparação completa entre os algoritmos está disponível no notebook.

O PCA mostrou que as duas primeiras componentes principais preservam **83,18% da variância explicada**, permitindo uma representação bidimensional adequada para visualização dos clusters.

---

## Perfis dos clusters

### Cluster 0 — Clientes de comportamento regular

- 4.335 clientes
- 99,93% da base
- Recency média: 92,47
- Frequency média: 4,27
- Monetary médio: 1.988,75

Esse grupo representa praticamente toda a base e apresenta comportamento de compra mais regular.

### Cluster 1 — Clientes de altíssimo valor com baixa recência

- 3 clientes
- 0,07% da base
- Recency média: 187,33
- Frequency média: 2,00
- Monetary médio: 96.730,13
- AvgOrderValue médio: 58.754,87
- TotalQuantity média: 57.746,67

Apesar de representar uma parcela muito pequena da base, esse grupo apresenta valores históricos de compra extremamente elevados. Ao mesmo tempo, possui menor frequência e maior distância desde a última compra, indicando necessidade de atenção para retenção e reativação.

---

## Principais recomendações

### 1. Retenção e reativação

Priorizar ações individualizadas para os clientes de altíssimo valor, buscando recuperar o engajamento e reduzir o risco de perda.

### 2. Estímulo à recorrência

Desenvolver campanhas direcionadas ao Cluster 0 para aumentar frequência de compra, ticket médio e relacionamento com os clientes.

### 3. Marketing orientado por dados

Utilizar a segmentação para adaptar campanhas e estratégias de relacionamento às características de cada grupo.

---

## Visualizações

O notebook apresenta:

- Elbow Method;
- análise de Silhouette;
- K-Distance Graph;
- dendrogramas;
- PCA 2D;
- PCA 3D;
- variância explicada pelo PCA;
- loadings;
- Radar Chart;
- Heatmap;
- distribuição de clientes por cluster;
- Box Plot de `Monetary`;
- participação da receita;
- Dashboard interativo em Plotly.

---

## Tecnologias utilizadas

- Python
- Pandas
- NumPy
- Scikit-learn
- Matplotlib
- Seaborn
- Plotly
- Jupyter Notebook

---

## Como executar

### 1. Clone o repositório

git clone git@github.com:Abnernnetto/pos-aprendizado-nao-supervisionado.git

### 2. Acesse a pasta do projeto

cd pos-aprendizado-nao-supervisionado

### 3. Crie o ambiente virtual

python -m venv .venv

### 4. Crie o ambiente virtual
macOS/Linux

source .venv/bin/activate

Windows

.venv\Scripts\activate

### 5. Instale as dependências

pip install -r requirements.txt

### 6. Execute o notebook

segmento_clientes.ipynb

Estrutura do projeto

pos-aprendizado-nao-supervisionado/
│
├── .gitignore
├── README.md
├── requirements.txt
└── segmento_clientes.ipynb