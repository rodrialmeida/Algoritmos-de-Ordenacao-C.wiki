# Testes e validação

## Teste automatizado: `tests/test_contagem.c`

O arquivo inclui `src/main.c` diretamente (com `main` renomeado), então testa o mesmo código do programa.

```powershell
gcc -std=c11 -O2 -Wall -Wextra -o bin/test_contagem.exe tests/test_contagem.c
bin\test_contagem.exe
```

Saída esperada: `verificacoes=31476 falhas=0`, com código de saída 0.

### O que é testado

1. **Corretude contra `qsort` e contagens contra fórmulas independentes.** Para n de 0 a 120, com 5 faixas de valores (muitos repetidos até valores quase todos distintos) e 4 ordens (aleatória, ordenada, inversa e quase-ordenada):
   - as versões sem contadores e as instrumentadas dos três algoritmos produzem exatamente o mesmo vetor que o `qsort`;
   - **Bubble Sort:** movimentações = 2 × inversões; comparações = soma das passadas, onde o número de passadas é min(m+1, n−1) e m é o maior número de elementos maiores à esquerda de um elemento;
   - **Insertion Sort:** movimentações = inversões + (n−1); comparações = inversões + número de elementos que encontram um elemento menor ou igual antes de chegar ao início;
   - as movimentações do Bubble Sort e do Quick Sort são pares (só há trocas).
   Os valores esperados são calculados por contagem direta em O(n²), de forma independente dos algoritmos.
2. **Fórmulas fechadas com n = 1.000:** ordenado (Bubble: n−1 comparações e 0 movimentações; Insertion: n−1 e n−1) e inverso (Bubble: n(n−1)/2 comparações e n(n−1) movimentações; Insertion: n(n−1)/2 comparações e n(n−1)/2 + n−1 movimentações).
3. **Quick Sort em casos pequenos calculados à mão** (comparações e movimentações): `[7]` (0 e 0), `[1,2]` (5 e 2), `[2,1]` (5 e 2) e `[1,2,3]` (6 e 2).
4. **Quick Sort sem degeneração com n = 100.000** em dados aleatórios, ordenados, inversos e todos iguais: o vetor sai ordenado e o número de comparações fica abaixo de 4.000.000.

Resultado da última execução (nesta revisão do projeto): **31.476 verificações, 0 falhas**.

## Verificação em tempo de execução

Em toda comparação, o próprio programa confere cada saída (ver [Metodologia](Metodologia)): vetor ordenado e com os mesmos elementos do original. Falhas aparecem como `FALHA` na tela, no relatório e no CSV, e o algoritmo não pode ser vencedor. Na bateria oficial, as 28 linhas têm `verificacao` igual a `OK`.

## Outras validações realizadas

- **Compilação** com `-std=c11 -O2 -Wall -Wextra` e também com `-pedantic`, sem avisos.
- **Dados externos:** os 4 arquivos de `dados/` carregam pelo menu e dão comparações e movimentações idênticas às dos casos internos de n = 10.000.
- **Reprodutibilidade dos dados:** `--gerar-exemplos` recria os 4 arquivos de exemplo byte a byte idênticos aos do repositório.
- **Reprodutibilidade das contagens:** uma bateria curta (até 5.000 elementos), executada em uma cópia separada, deu comparações e movimentações idênticas às do CSV oficial, e tempos no mesmo patamar.
- **Consistência entre saídas:** os valores do `relatorio_completo.txt` são idênticos aos do CSV nos 28 casos, e os gráficos regenerados a partir do CSV oficial saem idênticos aos publicados.
- **Falhas em arquivos externos na bateria:** em uma cópia temporária do projeto, `--bateria` com arquivo inexistente, arquivo vazio, arquivo com texto não numérico e uma combinação de arquivo válido com outro inexistente foi cancelada antes de qualquer teste, com mensagem `ERRO`, código de saída 2 e `resultados.csv` e `relatorio_completo.txt` sem alteração. Com 1 ou 4 arquivos válidos, a bateria terminou com código 0, e o número de linhas do CSV e o de casos do relatório foi igual ao previsto (5 e 8). Com o CSV impossível de gravar, o código foi 1.
- **Entradas inválidas:** texto, valor vazio, número fora do intervalo, arquivo inexistente, vazio ou com texto não numérico, e argumentos de linha de comando inválidos são tratados com aviso, sem encerrar o programa de forma anormal.

## Limitações conhecidas

- **Plataforma:** testado só no Windows, com GCC 6.3.0 (MinGW), em um único computador. O ramo POSIX do código (`clock_gettime`, `mkdir`) não foi compilado nem testado.
- **Tempos:** dependem da máquina e da carga do sistema. Com n = 100.000 há uma única execução por algoritmo. No cenário ordenado, os tempos de poucos microssegundos ficam perto da resolução do relógio (100 ns) e variam entre execuções.
- **Semente única:** os resultados oficiais usam a semente 12345.
- **Verificação por assinatura:** a conferência dos elementos usa soma e XOR, que não provam a equivalência de forma absoluta. Combinada com a checagem de ordenação e com os testes contra `qsort`, é suficiente para detectar erros de ordenação neste projeto.
- **Quick Sort:** a mediana de três evita o pior caso nos cenários testados, mas entradas construídas de propósito ainda podem degradá-lo.
- **Arquivos externos na bateria:** todo arquivo externo informado precisa ser lido por completo. Arquivo inexistente, vazio, com texto não numérico ou com mais de 100.000 valores cancela a bateria (ver acima). Nesse caso, o menu (opção 1) ainda aceita o arquivo com aviso, mas a bateria o recusa.
- **Escopo:** exatamente três algoritmos e até 100.000 elementos (limite `MAX`).

---

[← Instalação e uso](Instalacao-e-uso) | [Início](Home)
