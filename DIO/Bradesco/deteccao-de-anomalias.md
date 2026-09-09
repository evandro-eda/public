# 🔎 Detecção de Anomalias em Transações com Python

Projeto de Machine Learning desenvolvido para identificar **transações potencialmente anômalas ou fraudulentas**, utilizando técnicas de análise exploratória, balanceamento de classes, modelos supervisionados e não supervisionados e métodos de explicabilidade.

O objetivo é construir um pipeline completo, desde a preparação dos dados até a avaliação e interpretação das previsões do modelo.

---

## 📌 Sumário

* [Sobre o Projeto](#-sobre-o-projeto)
* [Objetivos](#-objetivos)
* [Arquitetura](#-arquitetura-do-projeto)
* [Tecnologias](#-tecnologias-utilizadas)
* [Dataset](#-dataset)
* [Análise Exploratória](#-análise-exploratória)
* [Pré-processamento](#-pré-processamento)
* [Avaliações e Técnicas de Balanceamento](#-avaliações-e-técnicas-de-balanceamento)
* [Modelos Utilizados](#-modelos-utilizados)
* [Modelos Avançados e Explicabilidade](#-modelos-avançados-e-explicabilidade)
* [Métricas](#-métricas-de-avaliação)
* [Resultados](#-resultados)
* [Como Executar](#-como-executar)
* [Estrutura do Projeto](#-estrutura-do-projeto)
* [Conclusões](#-conclusões)
* [Próximos Passos](#-próximos-passos)

---

# 🧠 Sobre o Projeto

Sistemas financeiros processam milhões de transações diariamente. Entre essas operações, uma pequena parcela pode apresentar comportamentos suspeitos ou fraudulentos.

Um dos principais desafios desse problema é o **desbalanceamento das classes**.

Em um conjunto realista de transações, podemos ter:

```text
Transações normais:    99,5%
Transações anômalas:    0,5%
```

Isso significa que um modelo que classifique praticamente tudo como "normal" pode apresentar uma acurácia elevada e, ainda assim, ser completamente inadequado para detectar fraude.

Por esse motivo, este projeto não utiliza apenas Accuracy como critério de sucesso.

O projeto explora:

* análise exploratória dos dados;
* tratamento de dados ausentes;
* normalização e transformação de variáveis;
* técnicas de balanceamento;
* modelos supervisionados;
* algoritmos de detecção de anomalias;
* otimização de hiperparâmetros;
* validação cruzada;
* Precision, Recall e F1-Score;
* PR-AUC e ROC-AUC;
* matriz de confusão;
* análise de threshold;
* explicabilidade com SHAP;
* análise das principais variáveis associadas às previsões.

---

# 🎯 Objetivos

## Objetivo principal

Desenvolver um modelo capaz de identificar transações potencialmente anômalas, priorizando a capacidade de detectar casos suspeitos sem gerar uma quantidade excessiva de falsos positivos.

## Objetivos específicos

1. Explorar o comportamento das transações.
2. Identificar padrões associados às anomalias.
3. Avaliar o nível de desbalanceamento dos dados.
4. Comparar diferentes estratégias de balanceamento.
5. Treinar modelos supervisionados e não supervisionados.
6. Avaliar os modelos utilizando métricas adequadas para classes desbalanceadas.
7. Otimizar o threshold de classificação.
8. Interpretar as decisões do modelo.
9. Identificar as variáveis mais importantes.
10. Construir um pipeline reprodutível de Machine Learning.

---

# 🏗️ Arquitetura do Projeto

```text
                ┌─────────────────────┐
                │       Dataset       │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │ Análise Exploratória│
                │       dos Dados     │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │   Pré-processamento │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │ Balanceamento /     │
                │ Class Weights       │
                └──────────┬──────────┘
                           │
              ┌────────────┴────────────┐
              ▼                         ▼
      ┌───────────────┐         ┌───────────────┐
      │ Supervisionado│         │ Não supervisionado
      └───────┬───────┘         └───────┬───────┘
              │                         │
              └────────────┬────────────┘
                           ▼
                ┌─────────────────────┐
                │      Avaliação      │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │  Otimização do      │
                │     Threshold       │
                └──────────┬──────────┘
                           │
                           ▼
                ┌─────────────────────┐
                │   Explicabilidade   │
                │       SHAP          │
                └─────────────────────┘
```

---

# 🛠️ Tecnologias Utilizadas

### Linguagem

* Python 3.11+

### Manipulação de dados

* Pandas
* NumPy

### Visualização

* Matplotlib
* Seaborn

### Machine Learning

* Scikit-learn
* XGBoost
* LightGBM

### Balanceamento

* imbalanced-learn
* SMOTE
* Random UnderSampling
* Class Weight

### Explicabilidade

* SHAP

### Ambiente

* Jupyter Notebook
* Git
* GitHub

---

# 📊 Dataset

O projeto pode utilizar um dataset público de transações financeiras contendo características das operações e uma variável alvo indicando se a transação é normal ou anômala.

Exemplo de estrutura:

| Feature              | Descrição                                 |
| -------------------- | ----------------------------------------- |
| `amount`             | Valor da transação                        |
| `transaction_time`   | Horário da transação                      |
| `merchant_category`  | Categoria do estabelecimento              |
| `customer_age`       | Idade do cliente                          |
| `account_age`        | Tempo da conta                            |
| `transaction_count`  | Número de transações recentes             |
| `distance_from_home` | Distância em relação ao endereço habitual |
| `device_score`       | Indicador relacionado ao dispositivo      |
| `is_anomaly`         | Variável alvo                             |

> **Importante:** em um projeto real, o dataset deve ser dividido antes de aplicar técnicas de balanceamento para evitar data leakage.

---

# 🔍 Análise Exploratória

A primeira etapa será entender a distribuição dos dados.

## Distribuição da variável alvo

```python
import seaborn as sns
import matplotlib.pyplot as plt

sns.countplot(data=df, x="is_anomaly")

plt.title("Distribuição das Classes")
plt.xlabel("Anomalia")
plt.ylabel("Quantidade")
plt.show()
```

Também será calculada a proporção das classes:

```python
df["is_anomaly"].value_counts(normalize=True) * 100
```

---

## Análise dos valores

Será analisada a distribuição de:

* valores das transações;
* frequência de transações;
* horários;
* categorias;
* distância;
* idade das contas;
* comportamento por cliente.

Exemplo:

```python
sns.histplot(
    data=df,
    x="amount",
    hue="is_anomaly",
    bins=50,
    kde=True
)

plt.title("Distribuição do Valor das Transações")
plt.show()
```

---

# 🧹 Pré-processamento

As etapas de preparação incluem:

1. tratamento de valores ausentes;
2. remoção de duplicidades;
3. tratamento de outliers;
4. codificação de variáveis categóricas;
5. normalização quando necessária;
6. criação de novas features;
7. separação entre treino e teste.

Exemplo:

```python
from sklearn.model_selection import train_test_split

X = df.drop(columns=["is_anomaly"])
y = df["is_anomaly"]

X_train, X_test, y_train, y_test = train_test_split(
    X,
    y,
    test_size=0.20,
    stratify=y,
    random_state=42
)
```

O parâmetro `stratify` é utilizado para preservar aproximadamente a mesma proporção das classes nos conjuntos de treino e teste.

---

# ⚖️ Avaliações e Técnicas de Balanceamento

Esta é uma das partes mais importantes do projeto.

Em problemas de detecção de fraude/anomalias, o desbalanceamento pode fazer com que modelos apresentem resultados aparentemente bons enquanto possuem baixa capacidade de encontrar os casos positivos.

Serão comparadas diferentes estratégias.

---

## 1. Baseline sem balanceamento

Primeiro será treinado um modelo utilizando os dados originais.

```python
from sklearn.ensemble import RandomForestClassifier

model = RandomForestClassifier(
    random_state=42
)

model.fit(X_train, y_train)
```

Esse modelo servirá como referência.

---

# 2. Class Weight

Uma alternativa é aumentar o peso da classe minoritária.

```python
model = RandomForestClassifier(
    class_weight="balanced",
    random_state=42
)

model.fit(X_train, y_train)
```

Essa abordagem apresenta uma vantagem importante: não cria novas observações artificialmente.

---

# 3. Random UnderSampling

Remove exemplos da classe majoritária.

```python
from imblearn.under_sampling import RandomUnderSampler

rus = RandomUnderSampler(
    random_state=42
)

X_train_under, y_train_under = rus.fit_resample(
    X_train,
    y_train
)
```

### Vantagem

* Reduz o tamanho do conjunto de treinamento.

### Desvantagem

* Pode eliminar informações relevantes da classe majoritária.

---

# 4. SMOTE

O SMOTE cria exemplos sintéticos da classe minoritária.

```python
from imblearn.over_sampling import SMOTE

smote = SMOTE(
    random_state=42
)

X_train_smote, y_train_smote = smote.fit_resample(
    X_train,
    y_train
)
```

### Vantagem

Pode melhorar o aprendizado da classe minoritária.

### Desvantagem

Pode gerar exemplos sintéticos pouco realistas quando aplicado sem cuidado.

---

# 🚨 Evitando Data Leakage

O balanceamento deve ser realizado **somente no conjunto de treinamento**.

Errado:

```text
Dataset
   ↓
SMOTE
   ↓
Train/Test Split
```

Correto:

```text
Dataset
   ↓
Train/Test Split
   ↓
      ┌─────────────┐
      │ Train       │ → SMOTE
      └─────────────┘

      ┌─────────────┐
      │ Test        │ → permanece original
      └─────────────┘
```

Quando possível, as técnicas de resampling devem ser incorporadas a um pipeline para que sejam aplicadas corretamente dentro de cada fold durante a validação cruzada.

---

# 🤖 Modelos Utilizados

O projeto compara diferentes abordagens.

## Baseline

### Logistic Regression

Serve como modelo de referência simples e interpretável.

```python
from sklearn.linear_model import LogisticRegression

model = LogisticRegression(
    class_weight="balanced",
    max_iter=1000
)

model.fit(X_train, y_train)
```

---

## Random Forest

Modelo baseado em múltiplas árvores de decisão.

```python
from sklearn.ensemble import RandomForestClassifier

model = RandomForestClassifier(
    n_estimators=300,
    class_weight="balanced",
    random_state=42,
    n_jobs=-1
)

model.fit(X_train, y_train)
```

---

## Gradient Boosting

Modelos de boosting serão utilizados para capturar relações não lineares.

Exemplos:

* XGBoost
* LightGBM
* HistGradientBoosting

Esses modelos são especialmente interessantes para dados tabulares.

---

# 🚀 Modelos Avançados e Explicabilidade

Além dos modelos tradicionais, o projeto explora técnicas avançadas.

## XGBoost

O XGBoost será utilizado como um dos principais modelos supervisionados.

Exemplo conceitual:

```python
from xgboost import XGBClassifier

model = XGBClassifier(
    n_estimators=300,
    max_depth=6,
    learning_rate=0.05,
    subsample=0.8,
    colsample_bytree=0.8,
    eval_metric="logloss",
    random_state=42
)

model.fit(X_train, y_train)
```

---

# 🕵️ Isolation Forest

Para complementar os modelos supervisionados, será utilizado um algoritmo de detecção de anomalias.

```python
from sklearn.ensemble import IsolationForest

model = IsolationForest(
    n_estimators=300,
    contamination="auto",
    random_state=42
)

model.fit(X_train)
```

O Isolation Forest é particularmente interessante quando não temos rótulos confiáveis para todos os eventos.

---

# 🧠 Autoencoder

Como extensão do projeto, pode ser implementado um Autoencoder.

A ideia é aprender uma representação das transações consideradas normais.

```text
Entrada
   ↓
Encoder
   ↓
Representação comprimida
   ↓
Decoder
   ↓
Reconstrução
```

Transações com erro de reconstrução elevado podem ser consideradas suspeitas.

---

# 📈 Avaliação dos Modelos

A avaliação não será baseada apenas em Accuracy.

As principais métricas serão:

### Precision

Entre as transações classificadas como anômalas, quantas realmente são anômalas?

```text
Precision = TP / (TP + FP)
```

### Recall

Entre todas as anomalias existentes, quantas foram encontradas?

```text
Recall = TP / (TP + FN)
```

### F1-Score

Equilíbrio entre Precision e Recall.

```text
F1 = 2 × (Precision × Recall) / (Precision + Recall)
```

---

# 📊 Matriz de Confusão

```python
from sklearn.metrics import confusion_matrix

cm = confusion_matrix(
    y_test,
    y_pred
)

sns.heatmap(
    cm,
    annot=True,
    fmt="d",
    cmap="Blues"
)

plt.xlabel("Predito")
plt.ylabel("Real")
plt.title("Matriz de Confusão")
plt.show()
```

A matriz permite analisar:

* True Positives;
* True Negatives;
* False Positives;
* False Negatives.

---

# 📉 Precision-Recall Curve

Para datasets altamente desbalanceados, a curva Precision-Recall será analisada em conjunto com ROC-AUC.

```python
from sklearn.metrics import precision_recall_curve

precision, recall, thresholds = precision_recall_curve(
    y_test,
    y_proba
)

plt.plot(
    recall,
    precision
)

plt.xlabel("Recall")
plt.ylabel("Precision")
plt.title("Precision-Recall Curve")
plt.show()
```

---

# 🎚️ Otimização do Threshold

Um dos objetivos do projeto será demonstrar que o threshold padrão de `0.5` nem sempre é o melhor para um sistema de fraude.

Por exemplo:

```text
Threshold 0.50
Recall:    82%
Precision: 61%

Threshold 0.35
Recall:    91%
Precision: 48%
```

A escolha dependerá do custo associado aos erros.

Se perder uma fraude for muito mais caro do que investigar uma transação legítima, podemos preferir um modelo com maior Recall.

---

# 💡 Explicabilidade com SHAP

Uma característica importante de um sistema de detecção de fraude é responder:

> "Por que essa transação foi considerada suspeita?"

Para isso será utilizado o SHAP.

```python
import shap

explainer = shap.TreeExplainer(model)

shap_values = explainer.shap_values(
    X_test
)

shap.summary_plot(
    shap_values,
    X_test
)
```

---

# 🌎 Explicabilidade Global

A análise global busca identificar quais variáveis mais influenciam o modelo.

Exemplo conceitual:

```text
Feature                  Importância
-------------------------------------
amount                   █████████████
distance_from_home       ██████████
transaction_count        ████████
device_score             ███████
account_age              █████
customer_age             ███
```

Isso permite entender o comportamento geral do modelo.

---

# 🔎 Explicabilidade Local

Também será analisada uma transação individual.

Exemplo:

```text
Transação #10482

Probabilidade de anomalia: 94%

Principais fatores:

+ Valor muito acima do padrão
+ Distância incomum
+ Dispositivo não habitual
+ Frequência elevada de transações
```

Essa abordagem é importante porque permite transformar uma previsão de Machine Learning em uma explicação compreensível para analistas e equipes de negócio.

---

# 🧪 Comparação dos Modelos

Será criada uma tabela consolidando os resultados.

| Modelo                  | Precision | Recall | F1 | ROC-AUC | PR-AUC |
| ----------------------- | --------: | -----: | -: | ------: | -----: |
| Logistic Regression     |         — |      — |  — |       — |      — |
| Random Forest           |         — |      — |  — |       — |      — |
| Random Forest + SMOTE   |         — |      — |  — |       — |      — |
| XGBoost                 |         — |      — |  — |       — |      — |
| XGBoost + Balanceamento |         — |      — |  — |       — |      — |
| Isolation Forest        |         — |      — |  — |       — |      — |

Os valores serão preenchidos após a execução dos experimentos.

---

# 🏆 Critério de Escolha do Modelo

O modelo vencedor não será necessariamente aquele que apresentar a maior Accuracy ou ROC-AUC.

A decisão considerará:

* Recall;
* Precision;
* F1-Score;
* PR-AUC;
* quantidade de falsos positivos;
* quantidade de falsos negativos;
* custo operacional;
* interpretabilidade;
* tempo de inferência.

A escolha final deverá refletir o contexto do negócio.

---

# 📁 Estrutura do Projeto

```text
fraud-anomaly-detection/
│
├── README.md
│
├── data/
│   ├── raw/
│   ├── processed/
│   └── README.md
│
├── notebooks/
│   ├── 01_exploratory_analysis.ipynb
│   ├── 02_preprocessing.ipynb
│   ├── 03_balancing.ipynb
│   ├── 04_baseline_models.ipynb
│   ├── 05_advanced_models.ipynb
│   ├── 06_model_evaluation.ipynb
│   └── 07_explainability_shap.ipynb
│
├── src/
│   ├── __init__.py
│   ├── preprocessing.py
│   ├── features.py
│   ├── balancing.py
│   ├── models.py
│   ├── evaluation.py
│   └── explainability.py
│
├── models/
│   └── .gitkeep
│
├── reports/
│   ├── figures/
│   └── model_comparison.csv
│
├── tests/
│   ├── test_preprocessing.py
│   └── test_features.py
│
├── requirements.txt
├── .gitignore
└── LICENSE
```

---

# ⚙️ Como Executar

## 1. Clonar o projeto

```bash
git clone https://github.com/seu-usuario/fraud-anomaly-detection.git

cd fraud-anomaly-detection
```

## 2. Criar ambiente virtual

```bash
python -m venv .venv
```

### Linux/macOS

```bash
source .venv/bin/activate
```

### Windows

```bash
.venv\Scripts\activate
```

## 3. Instalar dependências

```bash
pip install -r requirements.txt
```

## 4. Executar os notebooks

```bash
jupyter notebook
```

Depois, execute os notebooks na seguinte ordem:

```text
01 → Análise exploratória
02 → Pré-processamento
03 → Balanceamento
04 → Modelos baseline
05 → Modelos avançados
06 → Avaliação
07 → Explicabilidade
```

---

# 📦 requirements.txt

```text
pandas
numpy
scikit-learn
imbalanced-learn
xgboost
lightgbm
shap
matplotlib
seaborn
jupyter
joblib
```

---

# 🔬 Experimentos

O projeto será organizado em experimentos controlados.

### Experimento 1 — Baseline

```text
Dados originais
      ↓
Logistic Regression
      ↓
Avaliação
```

### Experimento 2 — Class Weight

```text
Dados originais
      ↓
Class Weight
      ↓
Random Forest
      ↓
Avaliação
```

### Experimento 3 — SMOTE

```text
Train
 ↓
SMOTE
 ↓
Random Forest
 ↓
Avaliação
```

### Experimento 4 — Boosting

```text
Train
 ↓
XGBoost
 ↓
Threshold Optimization
 ↓
Avaliação
```

### Experimento 5 — Anomaly Detection

```text
Dados
 ↓
Isolation Forest
 ↓
Score de anomalia
 ↓
Avaliação
```

---

# 📌 Principais Insights Esperados

Ao final do projeto, espera-se responder perguntas como:

### 1. O balanceamento melhora o modelo?

Nem sempre.

Uma técnica pode aumentar Recall, mas também aumentar significativamente os falsos positivos.

---

### 2. SMOTE é sempre melhor?

Não.

O desempenho depende da estrutura dos dados e da separação entre as classes.

---

### 3. Accuracy é uma boa métrica?

Para um problema altamente desbalanceado, geralmente não deve ser a métrica principal.

---

### 4. Qual o custo de um falso negativo?

Em fraude, um falso negativo representa uma fraude não detectada.

Esse tipo de erro pode ter impacto financeiro significativo.

---

### 5. Qual o custo de um falso positivo?

Um falso positivo pode bloquear ou encaminhar para revisão uma transação legítima.

Portanto, aumentar excessivamente o Recall pode gerar custo operacional.

---

### 6. O modelo consegue explicar suas decisões?

Com SHAP, podemos investigar quais características contribuíram para cada previsão.

---

# 🚀 Próximos Passos

Possíveis evoluções do projeto:

* criação de API com FastAPI;
* dashboard com Streamlit;
* monitoramento de drift;
* retreinamento automático;
* detecção em tempo real;
* feature store;
* Docker;
* CI/CD;
* testes automatizados;
* MLflow para tracking de experimentos;
* monitoramento de métricas em produção;
* alertas de transações suspeitas;
* comparação entre modelos supervisionados e não supervisionados.

---

# 🎯 Conclusão

Este projeto demonstra um pipeline completo de Machine Learning aplicado à detecção de anomalias em transações.

Mais do que simplesmente treinar um modelo, o projeto busca abordar os principais desafios encontrados em aplicações reais:

**dados desbalanceados → avaliação adequada → seleção de modelo → ajuste de threshold → explicabilidade → tomada de decisão.**

A combinação de técnicas de balanceamento, modelos avançados e explicabilidade permite construir uma solução mais robusta e, principalmente, mais próxima de um cenário real de aplicação financeira.

---

## 👨‍💻 Autor

Evandro Donizete Alves

Projeto desenvolvido para demonstrar conhecimentos em:

* Python
* Machine Learning
* Detecção de Anomalias
* Classificação
* Feature Engineering
* Balanceamento de Classes
* XGBoost
* Random Forest
* SHAP
* Avaliação de Modelos
* Explainable AI (XAI)

---

## ⭐ Se este projeto foi útil

Se você gostou do projeto, considere deixar uma ⭐ no repositório e acompanhar sua evolução.

Esse README já funciona como **projeto de portfólio**, mas eu recomendo ir além dele: criar os notebooks, o código em `src/`, gerar gráficos reais e colocar os resultados dos modelos na tabela. Isso transforma o repositório de uma documentação conceitual em um **projeto de Data Science executável e demonstrável**.

Se quiser, também posso montar a **estrutura completa do projeto com todos os arquivos Python (`src/`), notebooks, dataset de exemplo, `requirements.txt`, testes e código de treinamento**, pronta para você colocar no GitHub.
