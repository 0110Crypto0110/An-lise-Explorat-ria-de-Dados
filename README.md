# 📊 Análise Exploratória de Dados — Anime Recommendations Database

> **Disciplina:** Inteligência Artificial  
> **Docente:** Anderson Pinheiro Cavalcante  
> **Discentes:** Francielle Ayanne Da Silva · João Ricardo Justo Lins · Pedro Lucas Da Silva Santana

---

## 📖 Sobre o Projeto

Este repositório contém um notebook de **Análise Exploratória de Dados (EDA)** aplicada ao dataset público **[Anime Recommendations Database](https://www.kaggle.com/datasets/CooperUnion/anime-recommendations-database)** (Kaggle). O objetivo é investigar as características dos animes e compreender padrões de preferência do público por meio de técnicas estatísticas, visualizações e testes de hipóteses.

A análise segue uma abordagem incremental e metodológica, cobrindo desde o diagnóstico bruto do dataset (dimensões, distribuições, valores ausentes) até etapas mais avançadas, como transformação de variáveis, testes de normalidade, análise categórica, correlações e — em desenvolvimento — testes de hipóteses e modelagem.

---

## 📁 Dataset

| Arquivo | Descrição |
|---|---|
| `anime.csv` | Metadados dos animes: `anime_id`, `name`, `genre`, `type`, `episodes`, `rating`, `members` |
| `rating.csv` | Avaliações dos usuários (não utilizado nesta etapa) |

- **Fonte:** [Kaggle — Anime Recommendations Database](https://www.kaggle.com/datasets/CooperUnion/anime-recommendations-database)
- **Download:** feito automaticamente via `kagglehub`
- **Dimensões analisadas:** `12.294` linhas × `7` colunas (≈ `2,74 MB`)

---

## 🧭 Estrutura do Notebook

O progresso é rastreado por um **Sumário Visual** (`[x]` concluído / `[ ]` pendente):

### ✅ Concluído

| Seção | Conteúdo |
|---|---|
| **1. Setup** | Imports organizados e configuração visual global |
| **2. Download + Dataframe** | Carregamento via `kagglehub` e limpeza inicial (`episodes` → numérico) |
| **3. Visão Geral** | Dimensões, memória real, estatísticas descritivas, `skew` e análise de classes |
| **4. Valores Ausentes** | Contagem e %, visualização hierárquica, co-ocorrência estrutural e isolamento de linhas |
| **5. Distribuições** | Panorama categórico (`type` / `genre`), histogramas com KDE, outliers (uni e multivariada), transformação `log1p(members)` e reavaliação |
| **6. Diagnóstico de Normalidade** | Teste D'Agostino-Pearson e Q-Q Plots |
| **7. Análise Categórica Avançada** | Binarização de gêneros com `MultiLabelBinarizer` |
| **8. Correlações e Associação** | Matriz de Pearson, ranqueamento de pares, Pearson vs Spearman, co-ocorrência e *Lift* |

### 🚧 Em desenvolvimento

| Seção | Conteúdo |
|---|---|
| **9. Testes de Hipóteses** | Paramétricos (gêneros × `rating` / `log_members`), Mann-Whitney U, regressão controlando `type` |
| **10. Conclusões Consolidadas** | Síntese dos achados |

---

## 🔍 Principais Achados (até o momento)

- **Distribuições fortemente assimétricas:** `members` (skew ≈ 6,68) e `episodes` (skew ≈ 23,39) apresentam cauda longa à direita — motivando o uso de `log1p(members)`.
- **Nulos não são aleatórios:** há co-ocorrência estrutural entre `genre`, `type`, `episodes` e `rating`. Cerca de **34,1%** das linhas com nulos acumulam **2 ou mais** campos ausentes.
- **Perda aceitável com `dropna()`:** apenas **3,77%** (464 linhas) seriam descartadas — viável dependendo do contexto de modelagem.
- **Formato dominante:** `TV` (3.787 registros) e `OVA` (3.311) lideram a distribuição por tipo.
- **Ausência de normalidade confirmada:** testes e Q-Q Plots rejeitam a hipótese de normalidade, apontando para métodos **não-paramétricos** nas etapas seguintes.

---

## 🛠️ Tecnologias Utilizadas

- **Python 3**
- `pandas` — manipulação de dados
- `numpy` — operações vetoriais e numéricas
- `matplotlib` & `seaborn` — visualização
- `scipy.stats` — testes estatísticos
- `scikit-learn` — `MultiLabelBinarizer`
- `kagglehub` — download do dataset
- **Google Colab** (ambiente de execução)

---

## ▶️ Como Executar

### 1. Clonar o repositório

```bash
git clone https://github.com/<seu-usuario>/<nome-do-repo>.git
cd <nome-do-repo>
```

### 2. Instalar dependências

```bash
pip install pandas numpy seaborn matplotlib scipy scikit-learn kagglehub
```

### 3. (Opcional) Configurar credenciais do Kaggle

Caso o `kagglehub` exija autenticação:

```bash
export KAGGLE_USERNAME="seu_usuario"
export KAGGLE_KEY="sua_api_key"
```

> Alternativamente, utilize o arquivo `~/.kaggle/kaggle.json`.

### 4. Executar o notebook

**Via Jupyter:**

```bash
jupyter notebook Análise_Exploratória_de_Dados.ipynb
```

**Via Google Colab:**  
Faça upload do `.ipynb` no [Colab](https://colab.research.google.com/) — as dependências já estão pré-instaladas no ambiente.

---

## 📌 Estrutura do Repositório

```text
.
├── Análise_Exploratória_de_Dados.ipynb   # Notebook principal (EDA completa)
├── README.md                             # Este arquivo
└── (futuro) análise final / gráficos exportados
```

---

## 🗺️ Roadmap

- [x] Setup e carregamento dos dados
- [x] Diagnóstico de valores ausentes
- [x] Análise de distribuições e outliers
- [x] Transformação `log1p`
- [x] Testes de normalidade
- [x] Binarização de gêneros
- [x] Correlações e associações
- [ ] Testes de hipóteses (paramétricos e não-paramétricos)
- [ ] Modelagem de regressão com controle de confundidores
- [ ] Conclusões consolidadas

---

## 👥 Autores

| Nome |
|---|
| Francielle Ayanne Da Silva |
| João Ricardo Justo Lins |
| Pedro Lucas Da Silva Santana |

**Docente:** Anderson Pinheiro Cavalcante  
**Disciplina:** Inteligência Artificial

---

## 📄 Licença

Projeto de caráter **acadêmico**, desenvolvido como parte da avaliação da disciplina de Inteligência Artificial. O dataset é de domínio público e distribuído pelo Kaggle sob os termos originais da plataforma.

---

<p align="center">
  <i>“Dados são o novo petróleo — mas só refinados viram insight.”</i>
</p>
