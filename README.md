# 🤖 TelecomX - Parte 2: Modelagem Preditiva de Churn

## 📋 Descrição do Projeto

Este projeto implementa modelos de Machine Learning para predição de churn de clientes da empresa TelecomX, utilizando os dados tratados na Parte 1. O objetivo é desenvolver um sistema preditivo capaz de identificar clientes com alta probabilidade de cancelamento, permitindo ações proativas de retenção.

## 🎯 Objetivos

- **Objetivo Principal**: Desenvolver modelos preditivos para identificar clientes propensos ao churn
- **Objetivos Específicos**:
  - Pré-processar dados para modelagem
  - Implementar e comparar diferentes algoritmos de classificação
  - Avaliar performance dos modelos com métricas apropriadas
  - Identificar variáveis mais importantes para predição
  - Propor estratégias de retenção baseadas nos insights

## 📊 Dataset

- **Fonte**: Dados tratados da Parte 1 do projeto TelecomX
- **Registros**: 7.267 clientes
- **Variáveis**: 26 features após engenharia de características
- **Target**: Churn (Yes/No)
- **Balanceamento**: ~26.5% churn, ~73.5% não-churn

## 🛠️ Tecnologias Utilizadas

### Linguagem e Ambiente
- **Python 3.8+**
- **Jupyter Notebook**

### Bibliotecas Principais
- **Manipulação de Dados**: pandas, numpy
- **Visualização**: matplotlib, seaborn, plotly
- **Machine Learning**: scikit-learn
- **Balanceamento**: imbalanced-learn
- **Métricas**: sklearn.metrics

## 🔄 Metodologia

### 1. Pré-processamento
- Remoção de identificadores únicos
- Análise de balanceamento da variável target
- One-Hot Encoding para variáveis categóricas
- Normalização/Padronização de variáveis numéricas
- Análise de correlação

### 2. Modelagem
- **Divisão dos dados**: 80% treino, 20% teste (estratificada)
- **Modelos implementados**:
  - Regressão Logística (com normalização)
  - Random Forest (sem normalização)
  - Gradient Boosting (sem normalização)
  - SVM (com normalização)

### 3. Avaliação
- **Métricas utilizadas**:
  - Acurácia
  - Precisão
  - Recall (Sensibilidade)
  - F1-Score
  - ROC-AUC
  - Matriz de Confusão

## 📈 Resultados Esperados

### Performance dos Modelos
- Comparação detalhada entre os 4 algoritmos
- Identificação do melhor modelo baseado em F1-Score
- Análise de trade-offs entre precisão e recall

### Insights de Negócio
- Ranking das variáveis mais importantes
- Análise de impacto financeiro
- Estratégias de retenção personalizadas

## 📁 Estrutura do Projeto

```
TelecomXfinal/
├── 📄 README.md                    # Documentação completa do projeto
├── 📊 TelecomX_BR_executed.ipynb   # Notebook principal executado com resultados
├── 📊 TelecomX_Data.json          # Dataset completo para análise
└── 📋 TelecomX_dicionario.md      # Dicionário de dados e variáveis
```

### 📝 Descrição dos Arquivos Essenciais

#### 📊 **TelecomX_BR_executed.ipynb**
- Notebook Jupyter principal com toda a análise executada
- Contém EDA completa, modelagem preditiva e resultados
- Inclui visualizações, métricas de performance e insights
- **Formato**: Jupyter Notebook (.ipynb)
- **Tamanho**: ~2MB com outputs preservados

#### 📊 **TelecomX_Data.json**
- Dataset completo da TelecomX em formato JSON
- Contém 7.267 registros de clientes
- 26 variáveis incluindo target (Churn)
- **Formato**: JSON estruturado
- **Tamanho**: ~1.5MB

#### 📋 **TelecomX_dicionario.md**
- Dicionário completo das variáveis do dataset
- Descrições detalhadas de cada campo
- Tipos de dados e valores possíveis
- **Formato**: Markdown (.md)

#### 📄 **README.md**
- Documentação completa do projeto
- Metodologia, resultados e conclusões
- Instruções de execução e reprodução
- **Formato**: Markdown (.md)

## 🚀 Como Executar

### Pré-requisitos
```bash
pip install pandas numpy matplotlib seaborn plotly scikit-learn imbalanced-learn jupyter
```

### Execução
1. Clone ou baixe o projeto
2. Abra o Jupyter Notebook:
   ```bash
   jupyter notebook TelecomX_Parte2_ML.ipynb
   ```
3. Execute todas as células sequencialmente

## 📊 Principais Seções do Notebook

1. **🔧 Configuração e Importações**
   - Setup do ambiente
   - Importação de bibliotecas

2. **📥 Carregamento e Pré-processamento**
   - Recarga dos dados da Parte 1
   - Aplicação das transformações

3. **🔍 Análise Exploratória para ML**
   - Balanceamento da variável target
   - Codificação de variáveis categóricas
   - Análise de correlação

4. **⚙️ Preparação para Modelagem**
   - Separação de features e target
   - Divisão treino/teste
   - Normalização de dados

5. **🤖 Modelagem Preditiva**
   - Treinamento dos 4 modelos
   - Avaliação e comparação
   - Seleção do melhor modelo

6. **🎯 Análise de Importância**
   - Ranking de variáveis importantes
   - Interpretação dos resultados

7. **📈 Visualizações Avançadas**
   - Curvas ROC
   - Matrizes de confusão
   - Gráficos comparativos

8. **📋 Relatório Final**
   - Síntese dos resultados
   - Estratégias de retenção
   - Recomendações de negócio

## 🎯 Estratégias de Retenção

Baseadas nas variáveis mais importantes identificadas:

- **Clientes Novos**: Programa de onboarding robusto
- **Contratos Mensais**: Incentivos para migração para contratos anuais
- **Alto Valor Mensal**: Revisão de preços e ofertas de valor
- **Pagamento por Cheque**: Migração para débito automático
- **Baixo Valor Total**: Programas de fidelidade e cross-selling

**📊 Desafio concluído com sucesso | Especialização Data Science - Alura ONE**  
**👨‍🎓 André Lopes | 2025**

---

**Nota**: Este projeto é uma continuação da Parte 1, focando especificamente em Machine Learning e predição de churn. Os dados utilizados foram previamente tratados e preparados na etapa anterior.