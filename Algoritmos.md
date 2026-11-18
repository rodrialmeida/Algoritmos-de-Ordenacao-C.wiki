# Algoritmos

Os três algoritmos estão em `src/main.c`, na seção "Algoritmos de ordenacao (SEM contadores)". Cada um tem também uma versão instrumentada (`bubbleSortC`, `insertionSortC`, `quickSortC`) com a mesma lógica e contadores. As versões sem contadores são as únicas usadas para medir tempo (ver [Metodologia](Metodologia)). Para a análise de custo, veja [Complexidade](Complexidade).

## Bubble Sort

**Ideia:** percorre o vetor comparando pares adjacentes e troca os que estão fora de ordem. A cada passada, o maior elemento restante "sobe" até o fim. Por isso o laço interno vai só até `n-1-i`.

**Parada antecipada:** se uma passada inteira não faz nenhuma troca, o vetor já está ordenado e o algoritmo termina. É isso que dá o melhor caso O(n).

```c
void bubbleSort(int v[], int n){
    bool trocou;
    for (int i = 0; i < n - 1; i++){
        trocou = false;
        for (int j = 0; j < n - 1 - i; j++){
            if (v[j] > v[j + 1]){
                troca_int(&v[j], &v[j + 1]);
                trocou = true;
            }
        }
        if (!trocou) break;
    }
}
```

**Comportamento observável:**
- Ordenado: 1 passada, n−1 comparações, 0 trocas.
- Inverso: n(n−1)/2 comparações e n(n−1)/2 trocas, o pior caso.
- Cada passada move um elemento pequeno só uma posição para o início, por isso um elemento pequeno que está longe do começo exige muitas passadas.
- É estável (não troca elementos iguais).

## Insertion Sort

**Ideia:** mantém um prefixo ordenado. Para cada elemento `v[i]` (a "chave"), desloca para a direita os elementos maiores do prefixo e coloca a chave no espaço aberto.

```c
void insertionSort(int v[], int n){
    for (int i = 1; i < n; i++){
        int chave = v[i];
        int j = i - 1;
        while (j >= 0 && v[j] > chave){ v[j + 1] = v[j]; j--; }
        v[j + 1] = chave;
    }
}
```

**Comportamento observável:**
- Ordenado: cada chave é comparada uma vez, totalizando n−1 comparações e nenhum deslocamento.
- Inverso: cada chave é comparada com todo o prefixo, totalizando n(n−1)/2 comparações e n(n−1)/2 deslocamentos.
- O número de deslocamentos é exatamente o número de inversões do vetor, por isso o algoritmo é rápido em dados quase ordenados.
- É estável e não usa memória extra.

## Quick Sort

**Ideia:** divide e conquista. Escolhe um pivô, reorganiza o vetor de modo que os menores fiquem antes e os maiores depois, e ordena cada parte recursivamente.

**Variante implementada:**
- **Pivô: mediana de três** valores (primeiro, do meio e último elemento). Em dados ordenados ou inversos, o pivô cai no meio e as partições ficam equilibradas.
- **Partição de Hoare:** dois índices, `i` (da esquerda) e `j` (da direita), avançam um em direção ao outro e trocam elementos fora do lugar. Lida bem com valores repetidos, porque os índices param em elementos iguais ao pivô.
- **Recursão só na menor parte:** a parte maior é tratada pelo próprio laço `while`. Isso limita a profundidade da pilha a O(log n).

```c
void quickSort(int v[], int ini, int fim){
    while (ini < fim){
        int pivo = medianaDeTres(v[ini], v[ini + (fim - ini) / 2], v[fim]);
        int i = ini, j = fim;
        while (i <= j){
            while (v[i] < pivo) i++;
            while (v[j] > pivo) j--;
            if (i <= j){
                troca_int(&v[i], &v[j]);
                i++; j--;
            }
        }
        if (j - ini < fim - i){
            quickSort(v, ini, j);
            ini = i;
        } else {
            quickSort(v, i, fim);
            fim = j;
        }
    }
}
```

**Por que não o pivô no último elemento com partição de Lomuto:** nessa variante, dados ordenados ou inversos geram partições extremamente desbalanceadas (praticamente um elemento por vez), o que leva a custo O(n²) e a uma pilha de profundidade da ordem de n. A variante usada evita esse caso. As contagens medidas confirmam: com n = 100.000, o Quick Sort fez 1.731.086 comparações no cenário ordenado e 1.731.101 no inverso (ver [Resultados](Resultados)).

**Comportamento observável:**
- Não tem parada antecipada: mesmo em dados ordenados faz da ordem de n log n comparações.
- Não é estável.
- A mediana de três reduz, mas não elimina, o risco de pior caso: existem entradas construídas de propósito que a derrotam. Nenhum dos cenários testados é desse tipo.

## Versões instrumentadas

`bubbleSortC`, `insertionSortC` e `quickSortC` repetem a lógica acima, com um ponteiro para `Contagem` (`comp` e `mov`) que é incrementado a cada comparação entre elementos e a cada escrita no vetor. `quickSortC` usa `medianaDeTresC`, que conta as 2 ou 3 comparações realmente avaliadas. As definições exatas de comparação e movimentação estão em [Metodologia](Metodologia).

---

[← Objetivo e contexto](Objetivo-e-contexto) | [Início](Home) | [Complexidade →](Complexidade)
