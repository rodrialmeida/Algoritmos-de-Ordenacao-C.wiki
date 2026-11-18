# Resultados

Todos os números desta página vêm do CSV oficial (`resultados/resultados.csv`), gerado pela bateria de testes, e do relatório `resultados/relatorio_completo.txt`, gerado na mesma execução. As tabelas abaixo foram produzidas a partir do CSV por um script, sem digitação manual.

- **Ambiente:** AMD Ryzen 7 4700U, Windows 11 (10.0.26200), GCC 6.3.0 (MinGW), compilação com `-O2`. Resolução do relógio: 100 ns.
- **Semente:** 12345. **Casos:** 28 (24 internos e 4 externos). Todos verificados (`OK`), sem empates e sem resultados inválidos.
- **Tempo** em segundos, mediana de N execuções (9, 7, 5, 3 ou 1, conforme o tamanho; ver [Metodologia](Metodologia)). Com n = 100.000 há **uma única execução** por algoritmo.
- **Comparações e movimentações** vêm de uma passada separada com as versões instrumentadas e são determinísticas para os mesmos dados.

## Visão geral: quem foi mais rápido

Vitórias por menor tempo nos 6 tamanhos de cada cenário interno:

| Cenário | Bubble Sort | Insertion Sort | Quick Sort |
|---|---|---|---|
| Aleatório | 0 | 0 | 6 |
| Ordenado | 5 | 1 | 0 |
| Inverso | 0 | 0 | 6 |
| Quase-ordenado | 0 | 0 | 6 |
| **Total (24 casos)** | **5** | **1** | **18** |

## Cenário aleatório

### Tempo (s)

| n | Execuções | Bubble Sort | Insertion Sort | Quick Sort | Mais rápido |
|---|---|---|---|---|---|
| 1.000 | 9 | 0,0005679 | 0,0000969 | 0,0000217 | Quick Sort |
| 5.000 | 7 | 0,0145581 | 0,0027239 | 0,0003196 | Quick Sort |
| 10.000 | 5 | 0,0684996 | 0,0064629 | 0,0005773 | Quick Sort |
| 20.000 | 5 | 0,3763455 | 0,0326951 | 0,0012298 | Quick Sort |
| 50.000 | 3 | 3,0406378 | 0,2290189 | 0,0033168 | Quick Sort |
| 100.000 | 1 | 12,4531744 | 0,9589117 | 0,0069161 | Quick Sort |

### Comparações e movimentações

| n | Bubble: comparações | Bubble: movimentações | Insertion: comparações | Insertion: movimentações | Quick: comparações | Quick: movimentações |
|---|---|---|---|---|---|---|
| 1.000 | 499.035 | 493.598 | 247.794 | 247.798 | 14.486 | 5.392 |
| 5.000 | 12.494.014 | 12.498.264 | 6.254.125 | 6.254.131 | 88.114 | 32.206 |
| 10.000 | 49.992.855 | 50.032.358 | 25.026.174 | 25.026.178 | 185.459 | 69.306 |
| 20.000 | 199.972.422 | 199.779.500 | 99.909.740 | 99.909.749 | 391.735 | 148.242 |
| 50.000 | 1.249.865.722 | 1.243.703.906 | 621.901.944 | 621.901.952 | 1.078.841 | 401.702 |
| 100.000 | 4.999.872.185 | 5.002.848.552 | 2.501.524.260 | 2.501.524.275 | 2.245.482 | 854.038 |

**Leitura dos dados:**

- Com n = 100.000, o Quick Sort levou 0,0069161 s contra 0,9589117 s do Insertion Sort e 12,4531744 s do Bubble Sort. O Quick Sort foi cerca de 140 vezes mais rápido que o Insertion Sort e cerca de 1.800 vezes mais rápido que o Bubble Sort.
- O Insertion Sort foi cerca de 13,0 vezes mais rápido que o Bubble Sort. Os dois fazem uma ordem de grandeza parecida de comparações (2.501.524.260 contra 4.999.872.185), mas o Bubble Sort faz cerca de duas vezes mais movimentações (5.002.848.552 contra 2.501.524.275).
- De n = 50.000 para n = 100.000 (dobro da entrada), o tempo do Bubble Sort foi multiplicado por 4,1 e o do Insertion Sort por 4,2, perto do fator 4 esperado para O(n²). O do Quick Sort foi multiplicado por 2,1, perto do esperado para O(n log n).

## Cenário ordenado

### Tempo (s)

| n | Execuções | Bubble Sort | Insertion Sort | Quick Sort | Mais rápido |
|---|---|---|---|---|---|
| 1.000 | 9 | 0,0000005 | 0,000001 | 0,0000055 | Bubble Sort |
| 5.000 | 7 | 0,0000026 | 0,0000052 | 0,0000349 | Bubble Sort |
| 10.000 | 5 | 0,0000049 | 0,0000096 | 0,0000665 | Bubble Sort |
| 20.000 | 5 | 0,0000288 | 0,0000431 | 0,0001378 | Bubble Sort |
| 50.000 | 3 | 0,0000718 | 0,0000478 | 0,000387 | Insertion Sort |
| 100.000 | 1 | 0,0000479 | 0,0000956 | 0,0008283 | Bubble Sort |

### Comparações e movimentações

| n | Bubble: comparações | Bubble: movimentações | Insertion: comparações | Insertion: movimentações | Quick: comparações | Quick: movimentações |
|---|---|---|---|---|---|---|
| 1.000 | 999 | 0 | 999 | 999 | 10.031 | 1.022 |
| 5.000 | 4.999 | 0 | 4.999 | 4.999 | 63.630 | 5.904 |
| 10.000 | 9.999 | 0 | 9.999 | 9.999 | 137.247 | 11.808 |
| 20.000 | 19.999 | 0 | 19.999 | 19.999 | 294.480 | 23.616 |
| 50.000 | 49.999 | 0 | 49.999 | 49.999 | 815.549 | 65.534 |
| 100.000 | 99.999 | 0 | 99.999 | 99.999 | 1.731.086 | 131.070 |

**Leitura dos dados:**

- Bubble Sort e Insertion Sort fazem exatamente n−1 comparações em todos os tamanhos (para n = 100.000: 99.999). O Bubble Sort faz 0 movimentações e o Insertion Sort faz n−1 (as escritas da chave, que já está no lugar).
- O Quick Sort não tem parada antecipada e faz 1.731.086 comparações com n = 100.000, da ordem de n log n. Por isso fica mais lento: 0,0008283 s contra 0,0000479 s do Bubble Sort, cerca de 17,3 vezes.
- O Bubble Sort teve o menor tempo em 5 dos 6 tamanhos. Com n = 50.000, o Insertion Sort aparece como mais rápido (0,0000478 s contra 0,0000718 s), mas os dois fazem 49.999 comparações. A diferença é de poucas dezenas de microssegundos, perto da resolução do relógio, e deve ser lida como ruído de medição. Neste cenário, as contagens são mais confiáveis que o tempo.

## Cenário inverso

### Tempo (s)

| n | Execuções | Bubble Sort | Insertion Sort | Quick Sort | Mais rápido |
|---|---|---|---|---|---|
| 1.000 | 9 | 0,0008112 | 0,0001408 | 0,0000062 | Quick Sort |
| 5.000 | 7 | 0,0233458 | 0,0031358 | 0,0000361 | Quick Sort |
| 10.000 | 5 | 0,0869772 | 0,0158615 | 0,0000709 | Quick Sort |
| 20.000 | 5 | 0,3618777 | 0,0741655 | 0,0001522 | Quick Sort |
| 50.000 | 3 | 2,1204055 | 0,4816464 | 0,0004143 | Quick Sort |
| 100.000 | 1 | 8,476248 | 1,9324753 | 0,0008188 | Quick Sort |

### Comparações e movimentações

| n | Bubble: comparações | Bubble: movimentações | Insertion: comparações | Insertion: movimentações | Quick: comparações | Quick: movimentações |
|---|---|---|---|---|---|---|
| 1.000 | 499.500 | 999.000 | 499.500 | 500.499 | 10.039 | 2.020 |
| 5.000 | 12.497.500 | 24.995.000 | 12.497.500 | 12.502.499 | 63.645 | 10.904 |
| 10.000 | 49.995.000 | 99.990.000 | 49.995.000 | 50.004.999 | 137.263 | 21.808 |
| 20.000 | 199.990.000 | 399.980.000 | 199.990.000 | 200.009.999 | 294.497 | 43.616 |
| 50.000 | 1.249.975.000 | 2.499.950.000 | 1.249.975.000 | 1.250.024.999 | 815.563 | 115.532 |
| 100.000 | 4.999.950.000 | 9.999.900.000 | 4.999.950.000 | 5.000.049.999 | 1.731.101 | 231.068 |

**Leitura dos dados:**

- Bubble Sort e Insertion Sort fazem exatamente n(n−1)/2 comparações em todos os tamanhos (para n = 100.000: 4.999.950.000), o pior caso dos dois.
- O Bubble Sort faz uma troca por comparação, ou seja, n(n−1) movimentações (9.999.900.000). O Insertion Sort faz n(n−1)/2 deslocamentos mais n−1 escritas da chave (5.000.049.999).
- O Quick Sort não degenera neste cenário: 1.731.101 comparações e 231.068 movimentações. Levou 0,0008188 s, contra 1,9324753 s do Insertion Sort e 8,476248 s do Bubble Sort (cerca de 10.400 vezes mais rápido que o Bubble Sort).

## Cenário quase-ordenado

### Tempo (s)

| n | Execuções | Bubble Sort | Insertion Sort | Quick Sort | Mais rápido |
|---|---|---|---|---|---|
| 1.000 | 9 | 0,0003461 | 0,0000167 | 0,0000107 | Quick Sort |
| 5.000 | 7 | 0,0087402 | 0,0003398 | 0,0000616 | Quick Sort |
| 10.000 | 5 | 0,0367988 | 0,0009856 | 0,0001379 | Quick Sort |
| 20.000 | 5 | 0,1453477 | 0,0040786 | 0,0002881 | Quick Sort |
| 50.000 | 3 | 0,9299875 | 0,0258059 | 0,0007715 | Quick Sort |
| 100.000 | 1 | 3,7315852 | 0,0989697 | 0,0016552 | Quick Sort |

### Comparações e movimentações

| n | Bubble: comparações | Bubble: movimentações | Insertion: comparações | Insertion: movimentações | Quick: comparações | Quick: movimentações |
|---|---|---|---|---|---|---|
| 1.000 | 489.204 | 61.964 | 31.981 | 31.981 | 10.972 | 1.440 |
| 5.000 | 12.497.310 | 1.605.084 | 807.541 | 807.541 | 67.305 | 7.658 |
| 10.000 | 49.979.247 | 6.230.824 | 3.125.411 | 3.125.411 | 142.984 | 16.118 |
| 20.000 | 199.790.604 | 24.743.724 | 12.391.859 | 12.391.861 | 323.079 | 32.454 |
| 50.000 | 1.249.921.044 | 160.761.032 | 80.430.515 | 80.430.515 | 839.822 | 87.052 |
| 100.000 | 4.998.421.374 | 614.897.776 | 307.548.887 | 307.548.887 | 1.827.603 | 179.524 |

**Leitura dos dados:**

- Este é o cenário em que o Insertion Sort mais se aproxima do Quick Sort: 0,0989697 s contra 0,0016552 s com n = 100.000. O Insertion Sort faz 307.548.887 comparações, muito menos que no cenário aleatório (2.501.524.260), porque os elementos estão perto da posição final.
- O Bubble Sort quase não se beneficia da parada antecipada: faz 4.998.421.374 comparações, próximo do pior caso (4.999.950.000), pois cada passada move um elemento pequeno apenas uma posição em direção ao início do vetor, e um elemento pequeno que foi trocado para perto do fim exige muitas passadas. Levou 3,7315852 s, cerca de 37,7 vezes o tempo do Insertion Sort.
- O Quick Sort foi o mais rápido em todos os tamanhos, com 1.827.603 comparações e 179.524 movimentações com n = 100.000.

## Dados externos

Os quatro arquivos de `dados/` (10.000 valores cada) foram carregados pela bateria. Eles contêm os mesmos dados dos casos internos com n = 10.000, e as comparações e movimentações são idênticas às dos casos internos correspondentes.

| Arquivo | Bubble Sort (s) | Insertion Sort (s) | Quick Sort (s) | Mais rápido | Comparações e movimentações iguais às do caso interno? |
|---|---|---|---|---|---|
| `dados/aleatorio_10000.txt` | 0,0645089 | 0,0067134 | 0,0005667 | Quick Sort | Sim |
| `dados/ordenado_10000.txt` | 0,0000109 | 0,0000216 | 0,0001992 | Bubble Sort | Sim |
| `dados/inverso_10000.txt` | 0,0847177 | 0,014627 | 0,0000709 | Quick Sort | Sim |
| `dados/quase_ordenado_10000.txt` | 0,036091 | 0,0009884 | 0,000136 | Quick Sort | Sim |

## Conclusões

1. **O Quick Sort é a melhor escolha geral nos dados testados:** foi o mais rápido em 18 dos 24 casos internos e em 3 dos 4 externos, e fez de 1,7 a 2,2 milhões de comparações com n = 100.000, contra bilhões nos algoritmos quadráticos (exceto Insertion Sort no quase-ordenado: 307.548.887).
2. **O Bubble Sort e o Insertion Sort só vencem quando a entrada já está ordenada**, pois terminam em uma passada de n−1 comparações. Nos demais cenários, o custo quadrático domina a partir de alguns milhares de elementos.
3. **O Insertion Sort é sempre melhor que o Bubble Sort** nos cenários aleatório, inverso e quase-ordenado deste experimento, e fica próximo do Quick Sort quando os dados estão quase ordenados.
4. **A mediana de três e a partição de Hoare evitam o pior caso do Quick Sort** nos cenários ordenado e inverso, que degenerariam com o pivô no último elemento. As contagens confirmam: o Quick Sort fez 1.731.086 e 1.731.101 comparações nesses cenários com n = 100.000, e não bilhões.
5. **As contagens de operações confirmam a teoria:** n−1 comparações no ordenado e n(n−1)/2 no inverso para os dois algoritmos quadráticos, em todos os tamanhos.

## Limitações destes resultados

- Um único computador, Windows e GCC 6.3.0. Os tempos absolutos dependem da máquina e da carga do sistema; compare tendências, não valores absolutos.
- Com n = 100.000 há uma única execução por algoritmo, então esses tempos variam mais que os dos tamanhos menores.
- Tempos de poucos microssegundos (cenário ordenado) ficam perto da resolução do relógio e variam entre execuções.
- Uma única semente (12345). Outras sementes mudam os dados aleatórios e quase-ordenados e, com isso, os valores, mas não as tendências esperadas.
- Os gráficos usam apenas os casos internos ([Gráficos](Graficos)).

---

[← Metodologia](Metodologia) | [Início](Home) | [Gráficos →](Graficos)
