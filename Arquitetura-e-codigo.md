# Arquitetura e código

Todo o sistema está em um único arquivo, `src/main.c` (C11). O arquivo importa `windows.h` e `direct.h` no Windows e tem um ramo POSIX (`clock_gettime`, `mkdir`) que não foi compilado nem testado. Os testes (`tests/test_contagem.c`) incluem o `main.c` diretamente, então exercitam o mesmo código do programa.

## Constantes principais

| Constante | Valor | Uso |
|---|---|---|
| `MAX` | 100000 | Limite de elementos |
| `VALOR_MAX` | 1000000 | Valores internos aleatórios: 0 a 999.999 |
| `EXIBIR_MAX` | 200 | Máximo de valores impressos na tela (opções 4 e 7) |
| `SEMENTE_PADRAO` | 12345 | Semente inicial |
| `MAX_REPS` | 9 | Máximo de repetições por medição |
| `MAX_CASOS` | 96 | Casos guardados da última bateria |
| `TAM_EXEMPLOS` | 10000 | Tamanho dos arquivos de exemplo |

Caminhos de saída (relativos ao diretório de execução): `dados/`, `resultados/resultados.csv`, `resultados/relatorio_completo.txt`, `resultados/relatorio.txt`, `resultados/ordenados.txt`. O programa cria as pastas `dados/` e `resultados/` se não existirem.

## Vetores globais

Todos são estáticos, com `MAX` inteiros (cerca de 400 KB cada, 1,6 MB no total):

| Vetor | Função |
|---|---|
| `dados` | Conjunto de dados atual (menu) |
| `ordenado` | Saída do Quick Sort da última comparação (opções 7 e 12) |
| `trabalho` | Cópia sobre a qual cada algoritmo ordena; também serve de buffer de leitura de arquivos |
| `baseBateria` | Dados usados pela bateria de testes |

O estado do menu fica em `quantidade`, `tipoDados`, `nomeExterno`, `dadosTemSemente`, `sementeDados`, `semente` e `ultimo` (último `Resultado`). Os 28 casos da bateria ficam em `casos[]` (`nCasos`).

## Estruturas

- `Resultado`: um caso completo, com `n`, `tipo`, `cenario`, `origem`, `semente`, `repeticoes`, e, para cada algoritmo, `tempo`, `comp`, `mov` e `ok`. O campo `valido` indica se há resultado disponível.
- `Contagem`: contadores `comp` e `mov` das versões instrumentadas.
- `Assinatura`: soma e XOR do vetor, usados na verificação.

## Funções, por grupo

| Grupo | Funções |
|---|---|
| Utilidades e relógio | `troca_int`, `garantirPasta`, `agora`, `resolucaoRelogio` |
| Entrada segura | `lerLinha`, `lerInteiro` |
| Gerador de dados | `proximo`, `sorteio`, `gerarCenario` |
| Algoritmos (sem contadores) | `bubbleSort`, `insertionSort`, `medianaDeTres`, `quickSort`, `quickAdaptador` |
| Algoritmos instrumentados | `bubbleSortC`, `insertionSortC`, `medianaDeTresC`, `quickSortC`, `quickAdaptadorC` |
| Verificação | `assinar`, `estaOrdenado`, `verificar` |
| Medição | `repeticoesPara`, `mediana`, `executarComparacao` |
| Vencedor | `mascaraVencedores`, `todosOk`, `textoVencedor`, `chaveVencedor`, `chaveVerificacao` |
| Estado e exibição | `registrarDados`, `imprimirVetor`, `mostrarDados`, `mostrarOrdenados`, `salvarOrdenados`, `tabelaResultado`, `imprimirResultado` |
| Dados de entrada | `lerArquivoInteiros`, `carregarArquivo`, `gerarInterno`, `gerarArquivo`, `gerarExemplos`, `definirSemente` |
| Comparação e relatório | `compararDesempenho`, `gerarRelatorioTXT` |
| Bateria | `escreverLinhaCSV`, `executarCaso`, `escreverRelatorioCompleto`, `bateriaTestes`, `bateriaInterativa` |
| Menu e linha de comando | `mostrarMenu`, `ajuda`, `soDigitos`, `executarLinhaDeComando`, `main` |

As tabelas `FUNCOES[]` e `FUNCOES_C[]` guardam ponteiros para as versões sem e com contadores, na ordem Bubble, Insertion, Quick. Assim, `executarComparacao` trata os três algoritmos no mesmo laço.

## Fluxo de uma comparação

`executarComparacao(origem, n, resultado, saída, verbose)`:

1. calcula a assinatura do vetor original;
2. para cada algoritmo, repete N vezes: copia `origem` para `trabalho`, mede só a chamada de ordenação com `agora()` e verifica o resultado;
3. guarda a **mediana** dos tempos;
4. em uma passada separada, copia de novo, executa a versão instrumentada e guarda `comp` e `mov`, também verificando o resultado;
5. grava a ordenação do Quick Sort em `saída`, se solicitada.

Depois, `mascaraVencedores` decide vencedor, empate ou resultado inválido.

## Validações e tratamento de entrada

- **Entrada de números:** `lerInteiro` usa `fgets` e `strtoll`, rejeita texto, linha vazia e valores fora do intervalo, e só grava o valor depois de validado. Uma quantidade inválida nunca altera `quantidade`, o que evita acesso fora dos vetores.
- **Fim da entrada (EOF):** o menu encerra normalmente.
- **Menu:** opção inválida mostra aviso e o programa continua.
- **Arquivos:** `lerArquivoInteiros` lê para `trabalho`, e só um arquivo com pelo menos um inteiro substitui os dados atuais. Arquivo inexistente, vazio ou sem inteiros mantém os dados anteriores. No menu, arquivos com mais de `MAX` valores são truncados com aviso, e texto não numérico interrompe a leitura com aviso. Na bateria, essas duas situações são tratadas como erro (ver "Código de saída").
- **Invalidação de resultados:** `registrarDados` marca `ultimo.valido = false` sempre que os dados mudam, então as opções 6, 7 e 12 nunca usam um resultado antigo.
- **Linha de comando:** `--semente` exige inteiro de 0 a 4.294.967.295, e `--bateria` aceita N de 1.000 a 100.000. Argumento inválido mostra a ajuda e retorna código 2.
- **Código de saída da bateria:** `bateriaTestes` valida todos os arquivos externos antes de executar qualquer teste. Se algum não puder ser lido por completo (inexistente, vazio, com texto não numérico ou com mais de `MAX` valores), mostra `ERRO` para cada um, cancela a bateria sem alterar `resultados.csv` nem `relatorio_completo.txt` e retorna **2**. Retorna **1** se algum caso falhar na verificação, se não conseguir gravar os arquivos de saída ou se o número de casos executados for diferente do previsto. Retorna **0** apenas quando todos os casos previstos foram executados e verificados. A linha final informa "N de N casos", sempre igual ao número de linhas do CSV.

## Decisões de projeto

- **Dois conjuntos de algoritmos (com e sem contadores):** evita que o custo dos contadores entre nos tempos.
- **Mediana em vez de média:** reduz o efeito de execuções atípicas.
- **Gerador próprio:** mesma semente, mesmos dados, em qualquer máquina e compilador.
- **Arquivo único:** simplifica a compilação com um comando. O arquivo está organizado em seções comentadas.

---

[← Gráficos](Graficos) | [Início](Home) | [Instalação e uso →](Instalacao-e-uso)
