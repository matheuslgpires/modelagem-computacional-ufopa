# Modelagem e Previsão de Cenários Macroeconômicos: Uma Análise do PIB via Ajuste de Curvas e Simulação de Monte Carlo

Projeto da disciplina Modelagem Computacional I (Engenharia Física, UFOPA).

## Objetivo

Ajustar curvas ao logaritmo do PIB brasileiro e usar simulação de Monte Carlo para gerar cenários de crescimento para os próximos 10 anos.

## Metodologia

1. Ajuste de curvas polinomiais de graus 1, 2 e 3 sobre ln(PIB), por mínimos quadrados, comparando os modelos.
2. Cálculo da taxa de crescimento: g_t = ln(PIB_t / PIB_(t-1)).
3. Simulação de Monte Carlo com 10.000 trajetórias e horizonte de 10 anos, com taxas de crescimento sorteadas de uma distribuição normal (variante por bootstrap).
4. Definição de evento extremo: taxa de crescimento igual ou abaixo do percentil 5 do histórico.

## Arquivos

- `modelagem_pib_ajuste_montecarlo.ipynb`: código do ajuste de curvas e da simulação.
- `PIB do Brasil Ajuste de Curvas e Monte Carlo.pptx`: apresentação.
- Relatório em PDF: versão completa do projeto.

## Dados

Série histórica do PIB do Brasil, obtida no Kaggle. Confira no notebook o nome do arquivo de dados utilizado.

## Como executar

1. Instale as bibliotecas usadas no notebook, por exemplo:
   `pip install numpy pandas matplotlib scipy jupyter`
2. Abra `modelagem_pib_ajuste_montecarlo.ipynb` no Jupyter.
3. Execute as células em ordem.
