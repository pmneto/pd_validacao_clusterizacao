# Projeto de Validação de Modelos de Clusterização

Este projeto faz parte da disciplina *Validação de Modelos de Clusterização* e tem como objetivo aplicar técnicas clássicas de clusterização, analisar seus resultados e avaliar a qualidade dos agrupamentos por meio de métricas internas.

---

## 1. Objetivo do Projeto

- Selecionar uma base de dados adequada para clusterização.
- Examinar a faixa dinâmica das variáveis e realizar análise exploratória.
- Executar o pré-processamento necessário (limpeza, padronização etc.).
- Aplicar os algoritmos **K-Means** e **DBSCAN**.
- Avaliar a qualidade dos clusters utilizando métricas internas:
  - Silhouette Score
  - Davies–Bouldin Index
  - Calinski–Harabasz Score
- Comparar os resultados e interpretar as diferenças.
- Justificar quais algoritmos funcionam melhor para a base em questão.

---

## 2. Base de Dados

**Unsupervised Learning on Country Data**  
Kaggle: https://www.kaggle.com/datasets/rohan0301/unsupervised-learning-on-country-data

A base contém indicadores socioeconômicos de diversos países, permitindo identificar padrões globais entre eles.

---

## 3. Estrutura do Repositório

```
├── data/
│   ├── raw/                # Arquivo original da base de países
│   └── processed/          # Dados tratados e escalalizados
│
├── outputs/
│   ├── figures/            # Gráficos gerados ao longo do notebook
│   └── metrics/            # Tabelas de avaliação e comparações
│
├── pd_validacao_clusterizacao.ipynb   # Notebook principal
├── requirements.txt                   # Dependências utilizadas
└── README.md                          # Este arquivo
```

---

## 4. Tecnologias Utilizadas

- Python 3.9+
- Ambiente virtual (venv)
- Bibliotecas principais:
  - pandas
  - numpy
  - scikit-learn
  - seaborn
  - matplotlib

---

## 5. Pré-processamento

O pré-processamento incluiu:

- Remoção/ajuste de valores ausentes
- Padronização das variáveis com `StandardScaler`
- Avaliação da faixa dinâmica das dimensões via:
  - estatísticas descritivas
  - boxplots
  - histogramas
- Redução de dimensionalidade via PCA (2D e 3D) para visualização

---

## 6. Modelos de Clusterização

### **K-Means**

- Teste de K entre 2 e 10
- Avaliação com:
  - Silhouette Score
  - Davies–Bouldin Index
  - Calinski–Harabasz Score
  - Inércia (método do cotovelo)
- Determinação do K ótimo considerando estabilidade das métricas

### **DBSCAN**

- Seleção de `eps` via gráfico k-distance
- Ajuste de `min_samples`
- Visualização com PCA em 2D e 3D
- Comparação direta com o K-Means

---

## 7. Avaliação e Comparação dos Modelos

Foram utilizadas três métricas internas:

| Métrica | Melhor quando | Indica |
|--------|----------------|--------|
| Davies–Bouldin | Menor | Clusters mais separados |
| Silhouette | Maior | Separação e coesão dos grupos |
| Calinski–Harabasz | Maior | Compactação e separação |

Resultado geral: o **K-Means** apresentou desempenho mais consistente que o **DBSCAN**, que gerou muitos pontos como ruído devido à densidade pouco definida da base.

---

## 8. Conclusão

A análise mostrou que o K-Means é mais adequado para a estrutura desta base, produzindo clusters estáveis e interpretáveis. O DBSCAN não encontrou densidades bem definidas, resultando em agrupamentos pouco claros.

---

## 9. Execução

Para rodar o projeto:

```bash
pip install -r requirements.txt
jupyter notebook pd_validacao_clusterizacao.ipynb
```

---

## 10. Autor

Paulo — Projeto acadêmico para disciplina de Validação de Modelos de Clusterização.
