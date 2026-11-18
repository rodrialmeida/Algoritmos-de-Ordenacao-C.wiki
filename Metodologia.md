# Metodologia

## Princípios

- **Mesmos dados para todos:** cada algoritmo ordena uma cópia idêntica do mesmo vetor.
- **Dados reproduzíveis:** a geração depende só da semente, do tamanho e do cenário.
- **Medição de tempo livre de contadores:** os tempos usam as versões sem instrumentação.
- **Todo resultado é verificado** antes de ser aceito.

## Geração dos dados

### Gerador pseudoaleatório

O programa usa o gerador **SplitMix64** (funções `proximo` e `sorteio`), e não `rand()`. No Windows, `RAND_MAX` vale 32767, o que limitaria os valores e deixaria partes dos vetores sem embaralhar. A função `gerarCenario(v, n, cenário, semente)` combina a semente com `n` e com o cenário para iniciar o gerador. Assim, a mesma tripla (semente, n, cenário) sempre produz os mesmos dados, em qualquer ordem de execução.

- Semente padrão: **12345** (opção 13 do menu ou `--semente`).
- Semente 0 significa "usar o relógio"; o valor adotado é mostrado para ser anotado.

### Cenários

| Cenário | Chave no CSV | Como é gerado |
|---|---|---|
| Aleatório | `aleatorio` | Valores de 0 a 999.999 sorteados pelo gerador (podem se repetir) |
| Ordenado | `ordenado` | 0, 1, 2, ..., n−1 |
| Inverso | `inverso` | n, n−1, ..., 1 |
| Quase-ordenado | `quase_ordenado` | 0, 1, ..., n−1 com n/20 trocas aleatórias de pares (5% de n; com n ≤ 20, uma troca) |

### Tamanhos

- **Bateria:** 1.000, 5.000, 10.000, 20.000, 50.000 e 100.000 elementos.
- **Menu:** de 1 a 100.000 (limite `MAX`).

### Dados externos

Arquivos `.txt` com inteiros separados por espaço ou quebra de linha, até 100.000 valores. Os quatro arquivos de exemplo de `dados/` têm 10.000 valores cada e foram gerados pelo próprio programa com a semente 12345 (`--gerar-exemplos`). Por isso, têm os mesmos dados dos casos internos com n = 10.000, o que permite conferir que o caminho de leitura de arquivo produz as mesmas contagens.

## Medição de tempo

- **Relógio:** `QueryPerformanceCounter` no Windows (resolução de 100 ns na máquina de teste), com `clock_gettime` no ramo POSIX do código (não testado).
- **Tempo reportado:** **mediana** de N execuções, cada uma partindo de uma cópia nova dos dados. Só o tempo da ordenação é medido (a cópia e a verificação ficam de fora).
- **Execuções por tamanho:**

| Tamanho (n) | Execuções (N) |
|---|---|
| até 1.000 | 9 |
| até 5.000 | 7 |
| até 20.000 | 5 |
| até 50.000 | 3 |
| acima de 50.000 (100.000) | 1 |

Com N = 1 (n = 100.000) a mediana é a própria medida, então esses tempos têm mais variação.

## Instrumentação (comparações e movimentações)

As contagens vêm de uma **passada separada**, com as versões instrumentadas, executada depois da medição de tempo de cada algoritmo. Elas **nunca** entram nas medições de tempo.

- **Comparação:** cada avaliação de uma comparação entre dois elementos do vetor. Inclui as 2 ou 3 comparações da mediana de três do Quick Sort. Comparações de índices de laço não contam.
- **Movimentação:** cada escrita de um elemento no vetor, como o código executa.
  - Uma troca vale **2**.
  - Cada deslocamento do Insertion Sort vale **1**.
  - A inserção final da chave no Insertion Sort vale **1**, mesmo quando ela já está no lugar (por isso o Insertion Sort faz n−1 movimentações em dados ordenados).

**Medição de tempo, sem instrumentação.** Os tempos reportados vêm exclusivamente das versões sem contadores (`bubbleSort`, `insertionSort` e `quickSort`). Nenhum código de contagem é executado dentro do trecho cronometrado.

**Contagem de comparações e movimentações, em execução própria.** Depois de medir o tempo de cada algoritmo, o programa faz mais uma execução com a versão instrumentada (`bubbleSortC`, `insertionSortC` e `quickSortC`), sobre uma cópia nova dos mesmos dados. O tempo dessa execução não é medido nem registrado. O vetor resultante também é verificado. As contagens não dependem do relógio e são as mesmas sempre que os dados são os mesmos.

As versões instrumentadas executam operações a mais, por isso o tempo delas não é comparável ao das originais. O projeto não quantifica essa diferença, já que ela não influencia nenhum resultado reportado.

## Verificação

Após cada execução de cada algoritmo (tempo e contagem), o programa confere:

1. o vetor está em ordem não decrescente;
2. o vetor tem os mesmos elementos do original, comparando a soma e um XOR com multiplicação por constante (`assinar`, `verificar`).

Se qualquer execução falhar, o algoritmo é marcado como `FALHA` e não pode ser vencedor.

## Vencedor, empates e resultados inválidos

- **Vencedor:** menor tempo entre os algoritmos verificados.
- **Empate:** tempos que diferem menos que a resolução do relógio (100 ns). O resultado lista os algoritmos empatados (`empate:a|b` no CSV).
- **Resultado inválido:** nenhum algoritmo passou na verificação (`nenhum` no CSV).

Na bateria oficial, não houve empates nem resultados inválidos.

## Saídas

| Arquivo | Conteúdo |
|---|---|
| `resultados/resultados.csv` | Uma linha por caso (28 linhas) |
| `resultados/relatorio_completo.txt` | Relatório por tamanho e cenário, com resumo de vencedores |
| `resultados/relatorio.txt` | Relatório da última comparação feita no menu (opção 6, gerado sob demanda) |
| `resultados/ordenados.txt` | Vetor ordenado da última comparação (opção 12, gerado sob demanda) |

### Colunas do CSV

| Coluna | Significado |
|---|---|
| `cenario` | `aleatorio`, `ordenado`, `inverso`, `quase_ordenado` ou `externo` |
| `origem` | `interno` ou o caminho do arquivo externo |
| `tamanho` | Número de elementos |
| `semente` | Semente usada (`NA` para dados externos) |
| `repeticoes` | Execuções por algoritmo (N) |
| `bubble_s`, `insertion_s`, `quick_s` | Tempo em segundos (mediana) |
| `bubble_comp`, `insertion_comp`, `quick_comp` | Comparações |
| `bubble_mov`, `insertion_mov`, `quick_mov` | Movimentações |
| `verificacao` | `OK` ou `FALHA:<algoritmos>` |
| `vencedor` | `bubble`, `insertion`, `quick`, `empate:a\|b` ou `nenhum` |

## Ambiente do experimento oficial

AMD Ryzen 7 4700U, Windows 11 (10.0.26200), GCC 6.3.0 (MinGW), compilação com `-std=c11 -O2 -Wall -Wextra`.

---

[← Complexidade](Complexidade) | [Início](Home) | [Resultados →](Resultados)
