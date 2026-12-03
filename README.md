# Detector de Fraudes Bancárias - Banco Elas

Modelo de Machine Learning aplicado à segurança de transações bancárias, com foco na identificação de padrões associados a fraudes por meio da análise de dados e de algoritmos de classificação supervisionada.

A solução contempla o pré-processamento de dados transacionais, análise exploratória de dados (EDA), Feature Engineering, treinamento e avaliação comparativa de modelos de classificação binária, utilizando Decision Tree, Random Forest e Logistic Regression.

A abordagem inclui One-Hot Encoding, validação cruzada estratificada, análise de métricas de desempenho, ponderação de classes, avaliação de limiares de classificação e persistência do modelo selecionado para inferência de novas transações e estimativa da probabilidade de fraude.

## Principais resultados

| Indicador | Resultado |
|---|---:|
| Transações analisadas após o tratamento | 1.285 |
| Algoritmos comparados além do baseline | 3 |
| Modelo selecionado | Decision Tree |
| Accuracy no conjunto de teste | 98,96% |
| Precision no conjunto de teste | 92,86% |
| Recall no conjunto de teste | 81,25% |
| F1-Score no conjunto de teste | 86,67% |
| Ganho de Recall com Feature Engineering (validação cruzada) | +15,27 p.p. |

## Dataset

Base de dados composta por transações bancárias simuladas, realizadas entre maio e outubro de 2026.

| Característica | Valor |
|---|---:|
| Transações na base original | 1.298 |
| Transações após o tratamento | 1.285 |
| Transações legítimas | 1.233 |
| Transações fraudulentas | 52 |
| Taxa de fraude | 4,05% |
| Atributos originais | 15 |
| Features após o pré-processamento | 29 |

A base apresenta um desbalanceamento de classes, com predominância de transações legítimas, tornando a acurácia isolada insuficiente para avaliar a capacidade de detecção de fraudes.

A variável-alvo `suspeita` representa a rotulagem das transações:

- `0` - Transação legítima.
- `1` - Transação fraudulenta.

## Pipeline de Machine Learning

- **Data Cleaning:** tratamento de inconsistências, valores ausentes, duplicidades e valores inválidos, além da padronização de dados categóricos.

- **Exploratory Data Analysis (EDA):** investigação de padrões transacionais e identificação de atributos associados a fraudes.

- **Feature Engineering:** construção dos atributos `hora`, `dia_semana` e `prop_saldo`, incorporando características temporais e a proporção entre o valor da transação e o saldo bancário.

- **Data Preprocessing:** preparação das features e do target, exclusão de identificadores, One-Hot Encoding e divisão estratificada dos dados em conjuntos de treinamento (70%) e teste (30%).

- **Model Training:** estabelecimento do Baseline Model com `DummyClassifier` e treinamento dos modelos `DecisionTreeClassifier` e `RandomForestClassifier`.

- **Model Evaluation:** avaliação por meio de Accuracy, Precision, Recall, F1-Score, Confusion Matrix e Stratified K-Fold Cross-Validation com cinco divisões.

- **Model Selection:** seleção do modelo considerando o desempenho preditivo e o impacto dos erros de classificação no contexto bancário.

- **Model Persistence and Inference:** serialização do modelo e da estrutura das features para classificação de novas transações e estimativa da probabilidade de fraude.

- **Classification Threshold Tuning:** avaliação dos limiares de classificação de 0,5, 0,3 e 0,1 e seus impactos sobre as métricas e os erros de classificação.

- **Advanced Model Evaluation:** avaliação de Logistic Regression com `StandardScaler` em um Pipeline e Random Forest com ponderação de classes (`class_weight="balanced"`).

## Resultados da análise exploratória

A análise exploratória identificou dois padrões relevantes associados às fraudes presentes no dataset.

### Padrão principal

Transferências Pix para contas de destino novas, cujo valor compromete mais de 80% do saldo disponível da cliente.

### Padrão secundário

Transferências Pix para contas de destino novas, realizadas durante a madrugada, entre 0h e 4h, predominantemente de baixo valor.

| Característica analisada | Taxa de fraude |
|---|---:|
| Taxa geral do dataset | 4,05% |
| Transferências Pix | 6,8% |
| Transações superiores a R$ 1.000 | 13,0% |
| Transações realizadas durante a madrugada (0h às 5h) | 18,7% |
| Transações para contas de destino novas | 22,6% |
| Transações com `prop_saldo` superior a 0,8 | 31,9% |
| Destino novo combinado com `prop_saldo` superior a 0,8 | 100% |

As 36 transações que combinaram destino novo e `prop_saldo` superior a 0,8 estavam rotuladas como fraudulentas na base tratada, representando 69,23% das fraudes identificadas no dataset.

Os resultados correspondem aos padrões observados na base simulada e não constituem regras universais de identificação de fraudes bancárias.

## Desempenho dos modelos

### Avaliação no conjunto de teste

| Modelo | Accuracy | Precision | Recall | F1-Score |
|---|---:|---:|---:|---:|
| Dummy Classifier | 95,85% | 0,00% | 0,00% | 0,00% |
| Decision Tree | 98,96% | 92,86% | 81,25% | 86,67% |

As métricas Precision, Recall e F1-Score correspondem à classe positiva (fraude).

Apesar da elevada acurácia, o Dummy Classifier não identificou nenhuma fraude, evidenciando a inadequação da Accuracy como métrica isolada em problemas de classificação com classes desbalanceadas.

### Matriz de confusão - Decision Tree

| Classe real / Classe prevista | Normal | Fraude |
|---|---:|---:|
| Normal | 369 | 1 |
| Fraude | 3 | 13 |

A Decision Tree identificou corretamente 13 das 16 fraudes presentes no conjunto de teste, com três falsos negativos e um falso positivo.

### Validação cruzada estratificada

Resultados médios obtidos por meio de Stratified K-Fold Cross-Validation, com cinco divisões:

| Modelo | Precision | Recall |
|---|---:|---:|
| Decision Tree | 86,51% | 81,09% |
| Random Forest | 98,00% | 69,45% |
| Logistic Regression com `StandardScaler` | 78,33% | 59,82% |
| Random Forest com `class_weight="balanced"` | 98,00% | 69,45% |

A Decision Tree apresentou o maior Recall médio entre os modelos avaliados. A ponderação de classes não alterou os resultados médios apresentados pela Random Forest, enquanto a Logistic Regression apresentou desempenho inferior à Decision Tree em ambas as métricas.

### Impacto do Feature Engineering

Avaliação da contribuição da feature `prop_saldo` para o desempenho da Decision Tree por meio de validação cruzada:

| Configuração | Precision | Recall |
|---|---:|---:|
| Sem `prop_saldo` | 77,51% | 65,82% |
| Com `prop_saldo` | 86,51% | 81,09% |
| **Ganho em pontos percentuais** | **+9,00 p.p.** | **+15,27 p.p.** |

A inclusão da feature proporcionou ganhos nas duas métricas avaliadas, evidenciando a contribuição da engenharia de atributos para o desempenho preditivo.

### Ajuste dos limiares de classificação

Avaliação de diferentes pontos de corte aplicados às probabilidades estimadas pela Decision Tree no conjunto de teste, sem modificar ou retreinar o modelo.

| Threshold | Precision | Recall | TN | FP | FN | TP |
|---|---:|---:|---:|---:|---:|---:|
| 0,5 | 92,86% | 81,25% | 369 | 1 | 3 | 13 |
| 0,3 | 76,47% | 81,25% | 366 | 4 | 3 | 13 |
| 0,1 | 56,00% | 87,50% | 359 | 11 | 2 | 14 |

- **TN:** verdadeiros negativos.
- **FP:** falsos positivos.
- **FN:** falsos negativos.
- **TP:** verdadeiros positivos.

A redução do limiar para 0,3 aumentou a quantidade de falsos positivos sem proporcionar ganhos de Recall.

O limiar de 0,1 elevou o Recall em 6,25 pontos percentuais, permitindo identificar uma fraude adicional ao custo de dez falsos positivos adicionais em relação ao limiar de 0,5.

Os resultados evidenciam o trade-off entre a capacidade de detecção de fraudes e a classificação incorreta de transações legítimas.

A comparação dos limiares possui caráter exploratório, uma vez que foi realizada sobre o conjunto de teste, sem uma validação independente do limiar selecionado.

## Modelo selecionado

A Decision Tree foi selecionada com base no desempenho preditivo e no impacto dos erros de classificação no contexto bancário:

- **Falso positivo (FP):** classificação de uma transação legítima como suspeita, podendo gerar bloqueios indevidos e custos operacionais.
- **Falso negativo (FN):** classificação de uma transação fraudulenta como legítima, podendo resultar em perdas financeiras para a cliente e para a instituição.

A seleção priorizou o Recall, considerando o impacto financeiro das fraudes não detectadas, sem desconsiderar a Precision.

O limiar de classificação de 0,5 foi mantido por apresentar maior Precision entre os limiares avaliados, preservando uma capacidade de detecção de fraudes considerada adequada diante do trade-off entre falsos positivos e falsos negativos.

### Configuração do modelo

```python
DecisionTreeClassifier(
    max_depth=4,
    random_state=42
)
```

- **Base de treinamento final:** 1.285 transações.
- **Features:** 29.
- **Classification Threshold:** 0,5.
- **Modelo serializado:** `modelo_fraude.joblib`.
- **Estrutura das features:** `colunas.joblib`.

## Fluxo de inferência

```mermaid
flowchart TD
    A[Nova transação bancária] --> B[Validação e tratamento dos dados]
    B --> C[Feature Engineering]
    C --> D[One-Hot Encoding]
    D --> E[Alinhamento das features]
    E --> F[Decision Tree]
    F --> G[Estimativa da probabilidade de fraude]
    G --> H{Probabilidade >= 0.5?}
    H -->|Sim| I[Transação suspeita]
    H -->|Não| J[Transação normal]
```

A função `prever()` recebe os dados de uma transação bancária em um dicionário Python, aplica as transformações necessárias, alinha as features à estrutura utilizada no treinamento e realiza a inferência com o modelo persistido.

O resultado contém a classificação da transação e a probabilidade estimada de fraude.

### Exemplos de inferência

**Transação com características do padrão de fraude:**

| Atributo | Valor |
|---|---|
| Tipo de transação | Transferência |
| Modalidade | Pix |
| Conta de destino | Nova |
| Valor da transação | R$ 4.500,00 |
| Saldo anterior | R$ 5.000,00 |
| Proporção do saldo | 90% |

```python
{
    "suspeita": True,
    "probabilidade": 1.0
}
```

**Transação com características de uma operação legítima:**

| Atributo | Valor |
|---|---|
| Tipo de transação | Transferência |
| Modalidade | Pix |
| Conta de destino | Conhecida |
| Valor da transação | R$ 150,00 |
| Saldo anterior | R$ 5.000,00 |
| Proporção do saldo | 3% |

```python
{
    "suspeita": False,
    "probabilidade": 0.003
}
```

## Estrutura do repositório

```text
detector-fraudes-bancarias/
├── .github/
│   └── workflows/
│       ├── auto-pr.yml          
│       └── ci.yml               
├── ml/
│   ├── detector_fraudes.ipynb   
│   ├── transacoes_equipe_02.csv  
│   ├── modelo_fraude.joblib     
│   └── colunas.joblib           
├── .gitignore
├── requirements.txt            
└── README.md
```

## Tecnologias e ferramentas

### Ciência de Dados e Machine Learning

- Python
- Pandas
- NumPy
- Matplotlib
- Seaborn
- Scikit-learn
- Joblib

### Ambiente de desenvolvimento

- Google Colab
- Jupyter Notebook

### Engenharia de Software e versionamento

- Git
- GitHub
- GitHub Actions
- nbformat

## Execução

### Google Colab

1. Acesse o [Google Colab](https://colab.research.google.com/).
2. Abra o notebook `ml/detector_fraudes.ipynb`.
3. Faça o upload do dataset `transacoes_equipe_02.csv` no ambiente de execução.
4. Instale as dependências nas versões declaradas no `requirements.txt`.
5. Execute todas as células do notebook.

### Ambiente local

Instale as dependências a partir da raiz do repositório:

```bash
pip install -r requirements.txt
```

Abra o notebook em um ambiente Jupyter, utilizando o diretório `ml/` como diretório de trabalho, e execute todas as células.

A execução contempla o pipeline de Machine Learning, a avaliação comparativa dos modelos, a análise dos limiares de classificação, a geração dos arquivos `.joblib` e os testes de inferência.

## Integração Contínua (CI)

Integração contínua implementada com GitHub Actions para automatizar validações técnicas, verificar a integridade dos arquivos e controlar a integração das alterações ao repositório.

### Validações automatizadas

- Instalação das dependências Python com cache.
- Verificação da existência dos arquivos obrigatórios.
- Validação estrutural do notebook com `nbformat`.
- Validação da sintaxe Python das células de código.
- Verificação da integridade básica do dataset.

### Automação e controle de integração

- Criação automatizada de Pull Requests.
- Desenvolvimento em feature branches.
- Padronização de commits com Conventional Commits.
- Proteção das branches `main` e `develop`.
- Obrigatoriedade de Code Review e aprovação dos Pull Requests.
- Obrigatoriedade de resolução dos comentários de revisão.
- Obrigatoriedade de aprovação das validações da CI antes do merge.

## Desenvolvedoras

|[<img src="https://avatars.githubusercontent.com/u/154462801?v=4" width=115><br><sub>Isabela</sub>](https://github.com/isabelasiilva) | [<img src="https://avatars.githubusercontent.com/u/171888867?v=4" width=115><br><sub>Kerou</sub>](https://github.com/kerouavila) | [<img src="https://avatars.githubusercontent.com/u/92062517?v=4" width=115><br><sub>Mirian</sub>](https://github.com/MirianCr) | [<img src="https://media.licdn.com/dms/image/v2/D4D03AQFOoas8LcvvYg/profile-displayphoto-shrink_800_800/profile-displayphoto-shrink_800_800/0/1673640158171?e=1797465600&v=beta&t=BCKpwrNKjUuaL_9j7YnKLtukCQokWsMDlGC8v0wvCFg" width=115><br><sub>Natália</sub>](https://github.com/oliveiranatalia) | [<img src="https://avatars.githubusercontent.com/u/333580541?v=4" width=115><br><sub>Patrícia</sub>](https://github.com/patriciajessicabz) |
| :---: | :---: | :---: | :---: | :---: |

