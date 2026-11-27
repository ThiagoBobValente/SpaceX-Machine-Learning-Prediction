# 🚀 SpaceX Falcon 9 — Previsão de Pouso do Primeiro Estágio com Machine Learning

## 📌 Sobre o Projeto

Este projeto tem como objetivo desenvolver um modelo de Machine Learning capaz de prever se o primeiro estágio de um foguete Falcon 9, da SpaceX, conseguirá realizar um pouso bem-sucedido após o lançamento.

A SpaceX revolucionou o setor aeroespacial ao desenvolver foguetes parcialmente reutilizáveis. Uma das principais vantagens dessa tecnologia é a redução dos custos operacionais, uma vez que o primeiro estágio do foguete pode ser recuperado e utilizado em lançamentos futuros.

Nesse contexto, a capacidade de prever o sucesso do pouso representa uma informação estratégica para empresas interessadas em avaliar os custos e a viabilidade de lançamentos espaciais.

O projeto utiliza dados históricos de lançamentos da SpaceX para construir, treinar e avaliar diferentes algoritmos de classificação, buscando identificar aquele que apresenta o melhor desempenho na previsão dos pousos.

## 🎯 Objetivos

- Realizar uma análise exploratória dos dados (EDA).
- Preparar e padronizar os dados para Machine Learning.
- Definir a variável-alvo (target) para a classificação.
- Dividir os dados em conjuntos de treinamento e teste.
- Desenvolver modelos de classificação utilizando Scikit-Learn.
- Aplicar validação cruzada para avaliar os modelos.
- Encontrar os melhores hiperparâmetros utilizando GridSearchCV.
- Comparar o desempenho dos algoritmos.
- Identificar o modelo com melhor desempenho na previsão dos pousos.

## 🛠️ Tecnologias e Bibliotecas

| Tecnologia | Finalidade |
|---|---|
| Python | Linguagem de programação principal. |
| Pandas | Manipulação, organização e análise dos dados. |
| NumPy | Operações matemáticas e manipulação de arrays. |
| Matplotlib | Construção de visualizações gráficas. |
| Seaborn | Visualização estatística e matrizes de confusão. |
| Scikit-Learn | Desenvolvimento, treinamento e avaliação dos modelos de Machine Learning. |

### Algoritmos de Machine Learning

O projeto trabalha com os seguintes algoritmos de classificação:

- **Support Vector Machine (SVM):** algoritmo que busca encontrar o melhor hiperplano para separar diferentes classes.
- **Decision Tree (Árvore de Decisão):** algoritmo que utiliza regras de decisão para classificar os resultados.
- **K-Nearest Neighbors (KNN):** algoritmo que realiza classificações com base na proximidade entre observações.
- **Logistic Regression:** algoritmo de classificação utilizado no contexto de preparação e estudo do projeto.

## 📊 Base de Dados

O projeto utiliza conjuntos de dados disponibilizados pelo IBM Developer Skills Network.

São utilizados dois arquivos principais:

**dataset_part_2.csv**

Contém informações relacionadas aos lançamentos da SpaceX, incluindo:

- Número do voo (FlightNumber).
- Data do lançamento (Date).
- Versão do foguete (BoosterVersion).
- Massa da carga útil (PayloadMass).
- Órbita (Orbit).
- Local de lançamento (LaunchSite).
- Resultado do lançamento (Outcome).
- Histórico de voos do propulsor (Flights).
- Reutilização do propulsor (Reused).
- Identificação do propulsor (Serial).
- Coordenadas geográficas do lançamento.
- Classe de sucesso do pouso (Class).

**dataset_part_3.csv**

Contém as variáveis explicativas já transformadas e codificadas para utilização nos modelos de Machine Learning.

A base utilizada na etapa de modelagem apresenta 90 observações e 83 variáveis.

## 🔎 Metodologia

O desenvolvimento do projeto foi organizado nas seguintes etapas:

### 1. Carregamento e preparação dos dados

Importação dos conjuntos de dados utilizando Pandas e organização das informações em DataFrames.

São identificadas as variáveis disponíveis e a estrutura dos dados que serão utilizados na modelagem.

### 2. Análise Exploratória de Dados (EDA)

Investigação das características dos dados e das variáveis relacionadas aos lançamentos.

O objetivo é compreender os dados disponíveis e identificar informações relevantes para a previsão do sucesso dos pousos.

### 3. Definição da variável-alvo

A variável `Class` representa o resultado do pouso do primeiro estágio:

- **1:** pouso bem-sucedido.
- **0:** pouso malsucedido.

Essa variável será utilizada como referência para o treinamento dos modelos de classificação.

### 4. Padronização dos dados

Aplicação de técnicas de pré-processamento para colocar as variáveis numéricas em escalas comparáveis.

Essa etapa é especialmente importante para algoritmos como SVM e KNN, que podem ser influenciados pelas diferenças de escala entre as variáveis.

### 5. Divisão dos dados

Separação do conjunto de dados em duas partes:

- Dados de treinamento (Training Set).
- Dados de teste (Test Set).

O conjunto de treinamento é utilizado para desenvolver e ajustar os modelos, enquanto o conjunto de teste permite avaliar sua capacidade de generalização.

### 6. Treinamento e otimização dos modelos

Desenvolvimento dos algoritmos de classificação e utilização do `GridSearchCV` para encontrar combinações de hiperparâmetros que proporcionem melhores resultados.

A validação cruzada permite avaliar o desempenho dos modelos em diferentes divisões dos dados de treinamento.

### 7. Avaliação dos modelos

Comparação dos resultados utilizando métricas de classificação e matrizes de confusão.

A função `plot_confusion_matrix()` foi desenvolvida para visualizar a relação entre os resultados reais e as previsões realizadas pelos modelos.

### 8. Seleção do melhor modelo

Ao final do processo, os modelos são comparados utilizando seus resultados de validação cruzada.

O objetivo é identificar o algoritmo com melhor desempenho para prever o sucesso dos pousos do Falcon 9.

## 📈 Resultados

De acordo com a execução registrada no notebook, o modelo que apresentou o melhor resultado na comparação final foi a **Árvore de Decisão (Decision Tree)**.

<text emphasis="high">Resultados registrados:</text>

| Métrica | Resultado |
|---|---:|
| Melhor modelo | Decision Tree |
| Score de validação cruzada | 87,68% |
| Acurácia no conjunto de teste | 72,22% |

O resultado demonstra que a Árvore de Decisão apresentou o melhor score de validação cruzada entre os modelos comparados.

Entretanto, a diferença entre o desempenho na validação cruzada e no conjunto de teste indica que é importante investigar a capacidade de generalização do modelo e evitar conclusões baseadas apenas na validação cruzada.

## 🚀 Como Executar o Projeto

### 1. Clone o repositório

```bash
git clone https://github.com/SEU-USUARIO/NOME-DO-REPOSITORIO.git
```

### 2. Acesse a pasta do projeto

```bash
cd NOME-DO-REPOSITORIO
```

### 3. Instale as dependências

```bash
pip install pandas numpy matplotlib seaborn scikit-learn
```

### 4. Execute o notebook

Abra o arquivo `.ipynb` utilizando Jupyter Notebook, JupyterLab ou Google Colab.

**Observação:** o notebook original utiliza recursos específicos do ambiente JupyterLite, como `piplite` e `from js import fetch`, para instalar bibliotecas e carregar os arquivos CSV. Em um ambiente Python convencional, será necessário adaptar essas células para utilizar instalações via `pip` e carregamento dos dados com `pd.read_csv()`.

## 📚 Principais Aprendizados

O desenvolvimento deste projeto proporcionou experiência prática em diferentes etapas de um fluxo de trabalho de Machine Learning:

- Análise Exploratória de Dados (EDA).
- Preparação e transformação de dados.
- Padronização de variáveis.
- Engenharia de atributos e codificação de variáveis categóricas.
- Separação entre dados de treinamento e teste.
- Desenvolvimento de algoritmos de classificação.
- Otimização de hiperparâmetros com GridSearchCV.
- Validação cruzada.
- Avaliação de modelos utilizando métricas de classificação.
- Interpretação de matrizes de confusão.
- Comparação e seleção de modelos preditivos.

## 🔮 Possíveis Melhorias Futuras

Como oportunidades de evolução, o projeto poderá receber novas funcionalidades:

- Aplicar técnicas de balanceamento de classes, caso necessário.
- Investigar possíveis casos de overfitting.
- Avaliar Precision, Recall e F1-Score.
- Utilizar validação cruzada estratificada.
- Comparar diferentes estratégias de seleção de atributos.
- Investigar a importância das variáveis na previsão dos pousos.
- Construir um pipeline automatizado de Machine Learning.
- Desenvolver uma aplicação interativa com Streamlit para realizar previsões.

## 👨‍💻 Autor

Projeto desenvolvido como parte dos estudos práticos em Python, Ciência de Dados e Machine Learning, utilizando um caso de aplicação realista do setor aeroespacial.

**Objetivo:** desenvolver competências em análise de dados, preparação de variáveis, construção de modelos preditivos e avaliação de algoritmos de classificação.

## 📖 Referência

Projeto baseado no laboratório de Machine Learning do IBM Developer Skills Network.

---

⭐ Se este projeto foi interessante, considere deixar uma estrela no repositório!
