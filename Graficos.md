# Gráficos

Os 12 gráficos estão na pasta `graficos/` e são gerados por `scripts/gerar_graficos.py` a partir de `resultados/resultados.csv`. Cada gráfico mostra os três algoritmos em função do tamanho da entrada (1.000 a 100.000), para um cenário e uma métrica.

## Como ler

- O eixo x (tamanho) está em escala logarítmica.
- O eixo y está em escala logarítmica. Quando algum valor é zero (movimentações do Bubble Sort em dados ordenados), usa-se escala "symlog", e o zero aparece na base do eixo.
- Uma reta inclinada em escala log-log indica crescimento polinomial. Quanto mais inclinada, maior o expoente. As curvas do Bubble Sort e do Insertion Sort têm inclinação perto de 2 (O(n²)) nos cenários aleatório, inverso e quase-ordenado, e a do Quick Sort tem inclinação um pouco acima de 1 (O(n log n)).
- No cenário ordenado, os tempos ficam em microssegundos, perto da resolução do relógio (100 ns), e as curvas de tempo são irregulares. Nesse cenário, os gráficos de comparações e movimentações são mais informativos.
- Os gráficos usam só os casos internos (24 casos). Os 4 arquivos externos aparecem em [Resultados](Resultados).

## Cenário aleatório

| Métrica | Gráfico | Arquivo |
|---|---|---|
| Tempo | ![Tempo, aleatório](https://raw.githubusercontent.com/rodrialmeida/Algoritmos-de-Ordenacao-C/main/graficos/tempo_aleatorio.png) | `graficos/tempo_aleatorio.png` |
| Comparações | ![Comparações, aleatório](https://raw.githubusercontent.com/rodrialmeida/Algoritmos-de-Ordenacao-C/main/graficos/comparacoes_aleatorio.png) | `graficos/comparacoes_aleatorio.png` |
| Movimentações | ![Movimentações, aleatório](https://raw.githubusercontent.com/rodrialmeida/Algoritmos-de-Ordenacao-C/main/graficos/movimentacoes_aleatorio.png) | `graficos/movimentacoes_aleatorio.png` |

## Cenário ordenado

| Métrica | Gráfico | Arquivo |
|---|---|---|
| Tempo | ![Tempo, ordenado](https://raw.githubusercontent.com/rodrialmeida/Algoritmos-de-Ordenacao-C/main/graficos/tempo_ordenado.png) | `graficos/tempo_ordenado.png` |
| Comparações | ![Comparações, ordenado](https://raw.githubusercontent.com/rodrialmeida/Algoritmos-de-Ordenacao-C/main/graficos/comparacoes_ordenado.png) | `graficos/comparacoes_ordenado.png` |
| Movimentações | ![Movimentações, ordenado](https://raw.githubusercontent.com/rodrialmeida/Algoritmos-de-Ordenacao-C/main/graficos/movimentacoes_ordenado.png) | `graficos/movimentacoes_ordenado.png` |

## Cenário inverso

| Métrica | Gráfico | Arquivo |
|---|---|---|
| Tempo | ![Tempo, inverso](https://raw.githubusercontent.com/rodrialmeida/Algoritmos-de-Ordenacao-C/main/graficos/tempo_inverso.png) | `graficos/tempo_inverso.png` |
| Comparações | ![Comparações, inverso](https://raw.githubusercontent.com/rodrialmeida/Algoritmos-de-Ordenacao-C/main/graficos/comparacoes_inverso.png) | `graficos/comparacoes_inverso.png` |
| Movimentações | ![Movimentações, inverso](https://raw.githubusercontent.com/rodrialmeida/Algoritmos-de-Ordenacao-C/main/graficos/movimentacoes_inverso.png) | `graficos/movimentacoes_inverso.png` |

## Cenário quase-ordenado

| Métrica | Gráfico | Arquivo |
|---|---|---|
| Tempo | ![Tempo, quase-ordenado](https://raw.githubusercontent.com/rodrialmeida/Algoritmos-de-Ordenacao-C/main/graficos/tempo_quase_ordenado.png) | `graficos/tempo_quase_ordenado.png` |
| Comparações | ![Comparações, quase-ordenado](https://raw.githubusercontent.com/rodrialmeida/Algoritmos-de-Ordenacao-C/main/graficos/comparacoes_quase_ordenado.png) | `graficos/comparacoes_quase_ordenado.png` |
| Movimentações | ![Movimentações, quase-ordenado](https://raw.githubusercontent.com/rodrialmeida/Algoritmos-de-Ordenacao-C/main/graficos/movimentacoes_quase_ordenado.png) | `graficos/movimentacoes_quase_ordenado.png` |

## Como regenerar

```powershell
pip install matplotlib
python scripts/gerar_graficos.py
```

O script lê `resultados/resultados.csv` e grava os PNGs em `graficos/`. A partir do mesmo CSV, o resultado é sempre o mesmo.

---

[← Resultados](Resultados) | [Início](Home) | [Arquitetura e código →](Arquitetura-e-codigo)
