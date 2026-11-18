# Complexidade

## Resumo

| Algoritmo | Melhor caso | Caso médio | Pior caso | Espaço extra | Estável |
|---|---|---|---|---|---|
| Bubble Sort (com parada antecipada) | O(n) | O(n²) | O(n²) | O(1) | Sim |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) | Sim |
| Quick Sort (mediana de três + Hoare) | O(n log n) | O(n log n) | O(n²) | O(log n) | Não |

## Bubble Sort

- **Melhor caso O(n):** vetor já ordenado. A primeira passada não troca nada e o algoritmo para, com n−1 comparações.
- **Pior e médio caso O(n²):** no vetor inverso são n(n−1)/2 comparações e n(n−1)/2 trocas. Em dados aleatórios, o número de trocas é o número de inversões, cerca de n²/4, e as comparações ficam perto de n²/2.
- **Espaço O(1):** ordena no próprio vetor.

## Insertion Sort

- **Melhor caso O(n):** vetor ordenado. Cada chave é comparada uma vez com o elemento anterior.
- **Pior caso O(n²):** vetor inverso, com n(n−1)/2 comparações e deslocamentos.
- **Caso médio O(n²):** em dados aleatórios, o número de deslocamentos é cerca de n²/4. O custo total é proporcional a n + (número de inversões), por isso o algoritmo é rápido quando há poucas inversões.
- **Espaço O(1).**

## Quick Sort

- **Melhor e médio caso O(n log n):** as partições dividem o vetor de forma razoavelmente equilibrada, com cerca de log n níveis de recursão e custo linear por nível.
- **Pior caso O(n²):** acontece se todas as partições forem muito desbalanceadas (por exemplo, o pivô sempre o menor ou o maior elemento). Com a mediana de três, isso não ocorre em dados ordenados nem inversos, mas é teoricamente possível em entradas construídas contra essa escolha de pivô.
- **Espaço O(log n):** a recursão ocorre só na menor partição, então a profundidade da pilha fica limitada a log₂ n. Não usa vetor auxiliar.
- **Não estável:** a troca de elementos distantes pode inverter a ordem relativa de elementos iguais.

## Teoria e medição

A tabela abaixo compara fórmulas de custo com valores medidos pelo programa para n = 100.000 (dados do CSV oficial, ver [Resultados](Resultados)).

| Cenário | Algoritmo | Fórmula | Esperado | Medido |
|---|---|---|---|---|
| Ordenado | Bubble e Insertion, comparações | n−1 | 99.999 | 99.999 |
| Inverso | Bubble e Insertion, comparações | n(n−1)/2 | 4.999.950.000 | 4.999.950.000 |
| Inverso | Bubble, movimentações | n(n−1) | 9.999.900.000 | 9.999.900.000 |
| Inverso | Insertion, movimentações | n(n−1)/2 + (n−1) | 5.000.049.999 | 5.000.049.999 |
| Ordenado | Quick Sort, comparações | da ordem de n log₂ n ≈ 1.660.964 | ≈ 1,7 milhão | 1.731.086 |
| Inverso | Quick Sort, comparações | da ordem de n log₂ n ≈ 1.660.964 | ≈ 1,7 milhão | 1.731.101 |

Efeito do dobro de entrada (n = 50.000 para 100.000, cenário aleatório): o tempo dos algoritmos quadráticos foi multiplicado por cerca de 4 (Bubble Sort 4,1 e Insertion Sort 4,2), e o do Quick Sort por cerca de 2,1.

## Notas

- As contagens medem **operações**, que não dependem da máquina. O tempo depende de hardware, compilador e carga do sistema (ver [Metodologia](Metodologia)).
- Complexidade assintótica não diz tudo: no cenário ordenado, o Quick Sort faz O(n log n) comparações e perde para Bubble e Insertion, que fazem n−1.

---

[← Algoritmos](Algoritmos) | [Início](Home) | [Metodologia →](Metodologia)
