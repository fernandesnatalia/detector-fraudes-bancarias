# Detector de Fraudes Bancárias — Banco Elas

Projeto de Machine Learning desenvolvido para identificar possíveis fraudes em transações bancárias, utilizando análise de dados e algoritmos de classificação supervisionada.

A solução realiza o pré-processamento dos dados, a análise exploratória, a criação de novas variáveis, o treinamento e a avaliação de modelos, além da persistência do modelo selecionado para realizar previsões de novas transações.

## Objetivo

Desenvolver um modelo de classificação capaz de identificar transações bancárias suspeitas, contribuindo para a prevenção de fraudes e a segurança das operações financeiras.

O projeto utiliza aprendizado supervisionado para classificar as transações em duas categorias:

- **0 — Normal:** transação considerada legítima.
- **1 — Fraude:** transação identificada como fraudulenta.

Um dos objetivos específicos da equipe é investigar a proporção do saldo bancário comprometida por uma transação, utilizando essa informação na construção de atributos para o modelo.

## Tecnologias utilizadas

As principais tecnologias e ferramentas utilizadas no desenvolvimento do projeto foram:

- **Python:** linguagem de programação.
- **Google Colab:** ambiente de desenvolvimento e execução do notebook.
- **Pandas:** manipulação e análise dos dados.
- **NumPy:** operações numéricas.
- **Matplotlib:** visualização de dados.
- **Seaborn:** construção de gráficos estatísticos.
- **Scikit-learn:** preparação dos dados, treinamento e avaliação dos modelos de Machine Learning.
- **Joblib:** serialização e persistência do modelo.
- **Git e GitHub:** controle de versão e colaboração.
- **GitHub Actions:** execução de verificações automatizadas.

## Dataset

O projeto utiliza o arquivo `transacoes_equipe_02.csv`, composto por dados de transações bancárias simuladas.

O conjunto de dados contém informações utilizadas para identificar padrões associados a transações normais e fraudulentas.

A variável-alvo utilizada na classificação é `suspeita`, que representa o resultado esperado para cada transação.

## Funcionalidades

O projeto foi desenvolvido seguindo as etapas de um pipeline de Machine Learning.

### 1. Data Cleaning

- Inspeção inicial dos dados.
- Tratamento de valores ausentes.
- Padronização de dados categóricos.
- Tratamento de registros duplicados.
- Identificação e tratamento de valores inválidos.
- Implementação da função `limpar()` para organizar o processo de limpeza.

### 2. Exploratory Data Analysis (EDA)

- Análise da taxa geral de fraude.
- Investigação de padrões de comportamento associados às fraudes.
- Análise de transações por agrupamentos.
- Identificação de características relevantes para a classificação.

### 3. Feature Engineering

Criação de novos atributos para melhorar a capacidade de identificação de transações suspeitas.

Um dos pontos investigados pela equipe foi a proporção do saldo bancário comprometida pela transação, relacionando o valor movimentado ao saldo disponível antes da operação.

### 4. Data Preprocessing

- Preparação das variáveis preditoras (features).
- Definição da variável-alvo (target).
- Aplicação de One-Hot Encoding.
- Separação dos dados em conjuntos de treinamento e teste.

### 5. Model Training

Treinamento dos modelos de classificação supervisionada, incluindo:

- Dummy Classifier, utilizado como modelo de referência (baseline).
- Decision Tree Classifier.
- Random Forest Classifier.

### 6. Model Evaluation

Avaliação e comparação dos modelos utilizando métricas de desempenho, incluindo:

- Accuracy.
- Precision.
- Recall.
- Matriz de confusão.
- Validação cruzada estratificada (Stratified K-Fold).

### 7. Model Selection

Seleção do modelo definitivo considerando seu desempenho preditivo e o impacto dos erros de classificação para o negócio.

### 8. Model Persistence and Inference

- Treinamento definitivo do modelo selecionado.
- Serialização do modelo com Joblib.
- Persistência da estrutura de colunas utilizadas no treinamento.
- Implementação da função `prever()` para classificação de novas transações.
- Estimativa da probabilidade de fraude.
- Testes de previsão com novas entradas.

## Modelo selecionado

Após a avaliação comparativa, o modelo selecionado para a solução foi o **DecisionTreeClassifier**.

Os resultados obtidos na validação cruzada estratificada foram:

| Parâmetro | Resultado |
|---|---|
| Modelo | DecisionTreeClassifier |
| Precision média | 86,51% |
| Recall médio | 81,09% |
| Validação | Stratified K-Fold (5 folds) |
| Max depth | 4 |
| Random state | 42 |
| Limiar de classificação | 0,5 |

O limiar de classificação utilizado inicialmente é de 0,5:

- **Probabilidade inferior a 50%:** transação classificada como normal.
- **Probabilidade igual ou superior a 50%:** transação classificada como suspeita.

## Estrutura do projeto

A organização dos principais arquivos e diretórios do repositório é apresentada abaixo:

```text
detector-fraudes-bancarias/
│
├── .github/
│   └── workflows/
│       ├── ci.yml
│       └── auto-pr.yml
│
├── ml/
│   ├── detector_fraudes.ipynb
│   ├── transacoes_equipe_02.csv
│   ├── modelo_fraude.joblib
│   └── colunas.joblib
│
├── .gitignore
├── requirements.txt
└── README.md
```

### Principais arquivos

- `detector_fraudes.ipynb`: notebook principal, contendo as etapas de desenvolvimento do projeto.
- `transacoes_equipe_02.csv`: conjunto de dados utilizado na análise e no treinamento.
- `modelo_fraude.joblib`: arquivo com o modelo definitivo serializado.
- `colunas.joblib`: arquivo com a estrutura de colunas utilizada pelo modelo.
- `requirements.txt`: declaração das dependências do projeto.
- `.gitignore`: definição dos arquivos e diretórios ignorados pelo Git.
- `ci.yml`: workflow de validação automatizada.
- `auto-pr.yml`: workflow relacionado à criação automática de Pull Requests.
- `README.md`: documentação do projeto.

## Como executar o projeto

O desenvolvimento e a execução do projeto são realizados no Google Colab, com os arquivos versionados no GitHub.

### 1. Acessar o repositório

Acesse o repositório do projeto no GitHub:

https://github.com/fernandesnatalia/detector-fraudes-bancarias

É necessário possuir permissão de acesso ao repositório.

### 2. Abrir o notebook no Google Colab

- Localize o arquivo `ml/detector_fraudes.ipynb` no repositório.
- Abra o notebook no Google Colab.

### 3. Instalar as dependências

As dependências utilizadas no projeto estão declaradas no arquivo `requirements.txt`.

A instalação deve seguir as instruções disponíveis no ambiente Google Colab e no próprio notebook.

### 4. Executar o notebook

Execute as células do notebook na ordem apresentada, respeitando as etapas do pipeline:

1. Configuração inicial.
2. Data Cleaning.
3. Exploratory Data Analysis (EDA).
4. Model Training.
5. Model Evaluation.
6. Model Persistence and Inference.

O notebook contém as implementações e análises necessárias para acompanhar o desenvolvimento da solução.

### 5. Realizar previsões

Após a persistência do modelo, a função `prever()` pode ser utilizada para classificar novas transações e estimar a probabilidade de fraude, conforme a estrutura de entrada definida no notebook.

**Observação:** o projeto não possui uma aplicação web, frontend ou backend independente. Sua execução ocorre por meio do notebook no Google Colab.

## Comandos úteis

O fluxo de desenvolvimento deste projeto utiliza principalmente o Google Colab e o GitHub.

Não há comandos de inicialização de servidor ou frontend, pois a solução é executada em notebook.

Os comandos específicos de instalação e execução local não estão documentados nesta versão.

## Integração frontend e backend

O projeto não possui integração entre frontend e backend.

A solução foi desenvolvida como um componente de Machine Learning executado em notebook, responsável pelo processamento dos dados, treinamento, avaliação e inferência de transações.

## Validação funcional

As funcionalidades implementadas foram verificadas e os requisitos obrigatórios do projeto foram atendidos.

- O notebook executa integralmente sem erros.
- Os requisitos obrigatórios do projeto foram atendidos.
- As métricas e análises estão documentadas.
- A escolha do modelo definitivo está justificada.
- Os arquivos Joblib correspondem ao modelo definitivo.
- A função `prever()` foi testada e validada.
- As dependências estão declaradas corretamente.
- A versão do Scikit-learn é compatível com o modelo serializado.
- O README está atualizado.

## Validação automatizada (CI)

O projeto utiliza GitHub Actions para executar verificações automatizadas durante o processo de integração das alterações.

As seguintes validações foram concluídas:

- Instalação das dependências.
- Verificação dos arquivos obrigatórios.
- Validação estrutural do notebook.
- Validação da sintaxe Python.
- Validação da leitura e integridade básica do dataset.
- Aprovação do check `validar-notebook`.

## Próximos passos

Como possibilidades de evolução do projeto, podem ser considerados:

- Avaliação periódica do desempenho do modelo com novos dados.
- Investigação de novos atributos que possam contribuir para a identificação de fraudes.
- Ajuste do limiar de classificação conforme as necessidades do negócio.
- Evolução da solução para uma aplicação integrada a outros sistemas, caso esse escopo seja definido futuramente.


## Considerações finais

O projeto permitiu aplicar conceitos de análise de dados e aprendizado de máquina em um cenário de detecção de fraudes bancárias, percorrendo as principais etapas de desenvolvimento de um modelo supervisionado, desde a preparação dos dados até a persistência e inferência.

A solução consolida os conhecimentos trabalhados durante o bootcamp ElasTech, utilizando ferramentas e práticas de desenvolvimento colaborativo.

## Autoria

Projeto desenvolvido colaborativamente pela equipe ElasTech — Equipe 6.

**Desenvolvedoras:**

|[<img src="https://avatars.githubusercontent.com/u/154462801?v=4" width=115><br><sub>Isabela</sub>](https://github.com/isabelasiilva) | [<img src="https://avatars.githubusercontent.com/u/171888867?v=4" width=115><br><sub>Kerou</sub>](https://github.com/kerouavila) | [<img src="https://avatars.githubusercontent.com/u/92062517?v=4" width=115><br><sub>Mirian</sub>](https://github.com/MirianCr) | [<img src="https://media.licdn.com/dms/image/v2/D4D03AQFOoas8LcvvYg/profile-displayphoto-shrink_800_800/profile-displayphoto-shrink_800_800/0/1673640158171?e=1797465600&v=beta&t=BCKpwrNKjUuaL_9j7YnKLtukCQokWsMDlGC8v0wvCFg" width=115><br><sub>Natália</sub>](https://github.com/oliveiranatalia) | [<img src="https://avatars.githubusercontent.com/u/333580541?v=4" width=115><br><sub>Patrícia</sub>](https://github.com/patriciajessicabz)
| :-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------: | :----------------------------------------------------------------------------------------------------------------------------------------------: |:----------------------------------------------------------------------------------------------------------------------------------------------: |
