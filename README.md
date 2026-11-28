# Previsão Probabilística de Dengue: do Município à UF

Seleção automatizada de variáveis para previsão probabilística de casos semanais de dengue no Brasil. A modelagem é conduzida no **nível municipal** e as previsões são **agregadas por unidade federativa (UF)**, com avaliação pelo *Weighted Interval Score* (WIS).

Trabalho da disciplina **IND2622 — Ciência de Dados para Processos de Negócio** (PUC-Rio), construído a partir da participação no *3rd Infodengue–Mosqlimate Dengue Challenge* (IMDC).

---

## Pergunta de pesquisa

> **(QP1)** Conduzir a modelagem no nível municipal, agregando as previsões por UF, melhora a acurácia probabilística (WIS) frente aos referenciais que modelam diretamente no nível de UF — e esse eventual ganho se justifica frente ao custo computacional adicional?

A hipótese é que, como clima e variáveis ambientais variam fortemente entre municípios mas são quase constantes dentro de uma UF, o grão municipal pode carregar um sinal local que a agregação direta em UF dilui.

---

## Abordagem

Três cenários são comparados pelo WIS em quatro janelas de validação temporais (expansíveis):

| Cenário | Descrição | Modelo |
|---------|-----------|--------|
| **B1** | Baseline da literatura (univariado) | SARIMA sazonal (via termos de Fourier) |
| **B2** | Baseline do projeto (fluxo do IMDC) | *Ensemble* por *stacking* (Clássicos + MLP + ESN) |
| **E1** | Experimento proposto | Modelo global `HistGradientBoostingRegressor` com seleção automatizada de variáveis |

No cenário proposto (E1), um `Pipeline` + `GridSearchCV` (scikit-learn) trata a **estratégia de seleção de variáveis** como hiperparâmetro de uma única busca, comparando filtros (correlação de Pearson/Spearman) e métodos *embedded* (LASSO e importância por XGBoost). As previsões probabilísticas são obtidas por regressão quantílica.

---

## Estrutura do repositório

| Pasta | Conteúdo |
|-------|----------|
| `0_databases/` | Bases integradas (`forecast_database.parquet` no grão município × semana e `forecast_database_lagged.parquet`, com as defasagens). A subpasta `stacking/` guarda as previsões dos modelos-base do *ensemble* (`forecasts_classical_lagged`, `forecasts_mlp_lagged`, `forecasts_esn`). |
| `1_descriptive_analysis/` | Análise exploratória e **geração das defasagens** (lags climáticos por CCF e lags autorregressivos de casos), que produz a base *lagged*. |
| `2_forecast_models/` | Notebooks de modelagem: o baseline **SARIMA** (Fourier), o fluxo proposto **Pipeline + GridSearchCV**, e os modelos-base do *stacking*. |
| `3_results_classical/` | Previsões do baseline da literatura — `forecasts_classical_baseline.parquet` (SARIMA). |
| `4_results_stacking/` | Previsões do *ensemble* por *stacking* — `forecasts_stacking.parquet`. |
| `5_results_pipeline_grid/` | Saídas do fluxo proposto — `forecasts_pipeline_grid.parquet` (previsões por UF) e `cv_results.parquet` (tabela fatorial da busca). |
| `6_analises/` | Análises consolidadas: comparação de WIS por UF e por modelo (`WIS_por_UF_por_modelo.xlsx`), plano de experimentação com resultados e figuras. |

---

## Dados

Todos os dados são públicos e obtidos pela plataforma **Mosqlimate**, no grão município × semana epidemiológica (26 UFs; o Espírito Santo é excluído por inconsistências na coleta do desafio):

- **Casos de dengue** (Infodengue/SINAN) — variável-alvo;
- **Clima** — temperatura, precipitação, pressão e umidade (mín./méd./máx.), amplitude térmica, dias de chuva;
- **Oscilação oceânica** — índice ENSO;
- **População** municipal anual (DATASUS);
- **Ambientais** — bioma e clima de Köppen (*one-hot*); malha territorial (IBGE), para área e densidade;
- **Hierarquias de saúde** — relação município → UF → macrorregião.

Tratamentos de qualidade aplicados: imputação climática pela média da UF para três municípios sem medição; interpolação de cinco semanas faltantes de ENSO; e projeção da população de 2026 pelo crescimento médio dos três anos anteriores.

---

## Ordem de execução

1. **Criação da base** (`2_forecast_models/`): integra as fontes em `0_databases/forecast_database.parquet`.
2. **Análise e lags** (`1_descriptive_analysis/`): gera `0_databases/forecast_database_lagged.parquet`.
3. **Modelos**: SARIMA → `3_results_classical/`; *stacking* e modelos-base → `4_results_stacking/` e `0_databases/stacking/`; Pipeline + GridSearchCV → `5_results_pipeline_grid/`.
4. **Análise** (`6_analises/`): consolida o WIS por UF e por modelo e gera as figuras e tabelas.

Ajuste o caminho `BASE_DIR` no topo de cada notebook antes de rodar.

---

## Principais resultados

- O filtro por **correlação de Pearson** com dez variáveis obteve o melhor desempenho na busca; a seleção *embedded* por Random Forest foi descartada por consumir ~98,6% do tempo de busca sem ganho.
- O fluxo proposto foi **≈ 56× mais rápido** que o *stacking* (22 min contra 1.230,6 min).
- Em contrapartida, o WIS médio foi **≈ 24% pior** que o do *stacking*, embora o fluxo tenha superado o *stacking* na janela mais recente (V4) e vencido na **região Sul**.

Em resumo: descer ao município traz um ganho computacional expressivo, mas, na forma atual, a perda de acurácia ainda não compensa de modo geral — um ponto de partida para evoluir a abordagem.

---

## Requisitos

Python 3 com `pandas`, `numpy`, `scikit-learn`, `xgboost`, `pmdarima`, `openpyxl`, `pyarrow`, `matplotlib`, `tqdm`.

---

## Observações

- O WIS aqui é calculado sobre quatro intervalos de predição (50/80/90/95), e não sobre a grade completa de 23 quantis do IMDC; os valores absolutos, portanto, não são diretamente comparáveis aos reportados pela plataforma do desafio.
- A agregação das previsões municipais por UF assume comonotonia entre os quantis locais.
