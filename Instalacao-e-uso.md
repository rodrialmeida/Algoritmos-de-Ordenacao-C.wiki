# Instalação e uso

## Requisitos

- **Windows** com **GCC** (por exemplo MinGW) no `PATH`. O projeto foi compilado e testado com GCC 6.3.0 (MinGW) no Windows 11.
- **Python 3** com **matplotlib** (`pip install matplotlib`), só para gerar os gráficos.

## Compilação

Na raiz do projeto, no PowerShell:

```powershell
New-Item -ItemType Directory -Force bin
gcc -std=c11 -O2 -Wall -Wextra -o bin/main.exe src/main.c
```

A compilação não deve gerar avisos. A pasta `bin/` não é versionada.

## Execução

Execute sempre **a partir da raiz do projeto**, porque os caminhos `dados/` e `resultados/` são relativos ao diretório atual.

```powershell
bin\main.exe
```

### Menu interativo

| Opção | Ação |
|---|---|
| 1 | Carregar dados de arquivo (por exemplo `dados/inverso_10000.txt`) |
| 2 | Gerar dados aleatórios |
| 3 | Gerar um arquivo `.txt` com dados aleatórios |
| 4 | Mostrar dados originais (até 200 valores) |
| 5 | Comparar desempenho: tempo, comparações, movimentações, verificação e vencedor |
| 6 | Gerar o relatório da última comparação (`resultados/relatorio.txt`) |
| 7 | Mostrar dados ordenados (até 200 valores) |
| 8 | Gerar dados ordenados |
| 9 | Gerar dados inversos |
| 10 | Gerar dados quase-ordenados |
| 11 | Bateria de testes: grava `resultados/resultados.csv` e `resultados/relatorio_completo.txt` (inclui o arquivo carregado na opção 1) |
| 12 | Salvar os dados ordenados em `resultados/ordenados.txt` |
| 13 | Definir a semente (padrão 12345; 0 usa o relógio) |
| 14 | Gerar os 4 arquivos de exemplo em `dados/` |
| 0 | Sair |

Fluxo típico: opção 8, 9 ou 10 (ou 2, ou 1) para escolher os dados, depois opção 5 para comparar, e opção 6 para salvar o relatório. A opção 5 ordena com os três algoritmos e mostra a tabela de resultados. Com n = 100.000, o Bubble Sort leva alguns segundos.

### Linha de comando (sem menu)

| Comando | Efeito |
|---|---|
| `bin\main.exe --gerar-exemplos` | Gera os 4 arquivos de exemplo em `dados/` e sai |
| `bin\main.exe --bateria [N] [arquivos...]` | Executa a bateria sem menu. `N` é o tamanho máximo (1.000 a 100.000; padrão 100.000) |
| `... --semente S` | Define a semente (0 a 4.294.967.295) em qualquer um dos comandos acima |
| `bin\main.exe --ajuda` (ou `-h`) | Mostra o uso |

Exemplos:

```powershell
# bateria completa, incluindo os 4 arquivos externos de exemplo
bin\main.exe --bateria 100000 dados\aleatorio_10000.txt dados\ordenado_10000.txt dados\inverso_10000.txt dados\quase_ordenado_10000.txt

# bateria curta com outra semente
bin\main.exe --bateria 20000 --semente 777
```

A bateria completa leva alguns minutos, principalmente por causa do Bubble Sort com 50.000 e 100.000 elementos. **Ela sobrescreve** `resultados/resultados.csv` e `resultados/relatorio_completo.txt`. Os resultados publicados no repositório vieram de uma execução com a semente 12345 e os 4 arquivos de exemplo. Para reproduzir as contagens, use a mesma semente. Os tempos variam de uma máquina para outra.

**Arquivos externos e código de saída:** todo arquivo externo informado à bateria precisa existir e ser lido por completo (pelo menos um inteiro, sem texto não numérico e com no máximo 100.000 valores). A validação ocorre antes de qualquer teste. Se algum arquivo for inválido, a bateria é cancelada com `ERRO`, `resultados.csv` e `relatorio_completo.txt` não são alterados e o código de saída é 2. O código 1 indica falha de verificação, de gravação ou bateria incompleta, e 0 indica que todos os casos previstos foram executados e verificados. O resumo final mostra "N de N casos".

## Dados externos

Os arquivos de `dados/` têm 10.000 inteiros cada, gerados pelo programa com a semente 12345:

| Arquivo | Conteúdo |
|---|---|
| `dados/aleatorio_10000.txt` | Valores aleatórios (0 a 999.999) |
| `dados/ordenado_10000.txt` | 0, 1, 2, ... em ordem crescente |
| `dados/inverso_10000.txt` | 10000, 9999, ... em ordem decrescente |
| `dados/quase_ordenado_10000.txt` | Ordenado, com 500 trocas aleatórias de pares |

Formato aceito: inteiros separados por espaço ou quebra de linha, até 100.000 valores (o excedente é ignorado, com aviso). Texto não numérico interrompe a leitura, com aviso.

**Como usar:** execute `bin\main.exe`, escolha a opção **1**, digite o caminho (por exemplo `dados/inverso_10000.txt`) e escolha a opção **5**. Para criar um arquivo aleatório de outro tamanho, use a opção 3.

## Gráficos

```powershell
pip install matplotlib
python scripts/gerar_graficos.py
```

O script lê `resultados/resultados.csv` e grava 12 PNGs em `graficos/`. Também aceita o caminho do CSV e da pasta de saída como argumentos.

## Testes

```powershell
gcc -std=c11 -O2 -Wall -Wextra -o bin/test_contagem.exe tests/test_contagem.c
bin\test_contagem.exe
```

Veja [Testes e validação](Testes-e-validacao).

## Estrutura de pastas

```
.
├── src/
│   └── main.c                    código-fonte do sistema
├── tests/
│   └── test_contagem.c           testes de corretude e das contagens
├── scripts/
│   └── gerar_graficos.py         gera os gráficos a partir do CSV
├── dados/                        4 arquivos externos de exemplo (.txt)
├── resultados/
│   ├── resultados.csv            resultados da bateria (28 casos)
│   └── relatorio_completo.txt    relatório por tamanho e cenário
├── graficos/                     12 gráficos (.png)
├── README.md
├── README_EN.md
└── .gitignore
```

A pasta `bin/` (executáveis) é criada na compilação e não é versionada. `resultados/relatorio.txt` e `resultados/ordenados.txt` são criados sob demanda pelo menu e também não são versionados.

---

[← Arquitetura e código](Arquitetura-e-codigo) | [Início](Home) | [Testes e validação →](Testes-e-validacao)
