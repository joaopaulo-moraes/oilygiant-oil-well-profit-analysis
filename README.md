# Seleção de Regiões e Poços de Petróleo — OilyGiant

Neste projeto, construí modelos de **Regressão Linear** para estimar o volume de reservas (`product`) em novos poços de petróleo em três regiões (`geo_data_0.csv`, `geo_data_1.csv` e `geo_data_2.csv`, com 100.000 registros iniciais cada) e utilizei **Bootstrapping** para analisar lucro potencial, intervalos de confiança e risco financeiro na escolha da região mais atrativa para a **OilyGiant** (orçamento de US$ 100 milhões para 200 poços, receita de US$ 4.500 por unidade/milhar de barris, ponto de equilíbrio de ~111,11 unidades por poço e limite máximo de risco de 2,5%).

## Preparação e Modelagem Preditiva

Utilizando **Python**, **Pandas**, **NumPy** e **scikit-learn**, realizei a preparação dos dados e a validação de regressão linear em cada região:

* **Limpeza e variáveis:** Verifiquei ausência de nulos e linhas duplicadas exatas, removi registros com `id` duplicado e descartei a coluna identificadora `id` antes da modelagem, mantendo a escala original de `f0`, `f1` e `f2`.
* **Desempenho na validação (`test_size=0.25`, `random_state=12345`):**
  * **Data0:** previsão média de ~92,79 e **RMSE de ~37,85** (próximo ao desvio padrão de ~44,29).
  * **Data1:** previsão média de ~69,18 e **RMSE de ~0,89** (bem abaixo do desvio padrão de ~45,94, indicando alta capacidade preditiva).
  * **Data2:** previsão média de ~94,87 e **RMSE de ~40,08** (próximo ao desvio padrão de ~44,75).

## Cálculo de Lucro e Bootstrapping

* **Seleção direta dos top 200 poços:** Na estimativa pontual sobre o conjunto de validação, **Data0** apresentou o maior lucro bruto estimado (~US$ 33,65 mi), acima de **Data2** (~US$ 25,01 mi) e **Data1** (~US$ 24,15 mi).
* **Simulação por Bootstrapping (1.000 amostras, `n_explored=500`, `n_wells=200`, `seed=12345`):**
  * **Data1:** lucro médio de **~US$ 4,78 mi**, IC de 95% entre **~US$ 0,90 mi e ~US$ 8,67 mi**, e risco de prejuízo de **1,2%** (única região abaixo do limite de 2,5%).
  * **Data0:** lucro médio de **~US$ 3,81 mi**, IC de 95% entre **~US$ -1,43 mi e ~US$ 8,91 mi**, e risco de **7,7%**.
  * **Data2:** lucro médio de **~US$ 3,31 mi**, IC de 95% entre **~US$ -1,90 mi e ~US$ 8,40 mi**, e risco de **11,3%**.

## Conclusão de Negócio

Recomendei a região **Data1**, pois é a única com risco de prejuízo dentro do teto de 2,5% (1,2%) e intervalo de confiança de 95% inteiramente positivo, ao contrário da análise pontual isolada dos top 200 poços que não capturava a incerteza da amostragem e do erro de previsão nas outras regiões.

## Ferramentas e Bibliotecas

* **Python**, **Pandas**, **NumPy** e **scikit-learn** (`train_test_split`, `LinearRegression`, `mean_squared_error`).
