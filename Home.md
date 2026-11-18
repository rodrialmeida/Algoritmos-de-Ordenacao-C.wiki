# Comparação de Algoritmos de Ordenação em C

Documentação detalhada do projeto da APS: um sistema em C que compara **Bubble Sort**, **Insertion Sort** e **Quick Sort** por tempo de execução, número de comparações e número de movimentações, com dados internos e externos, seis tamanhos (1.000 a 100.000) e quatro cenários (aleatório, ordenado, inverso e quase-ordenado).

## Índice

| Página | Conteúdo |
|---|---|
| [Objetivo e contexto](Objetivo-e-contexto) | Objetivo acadêmico, requisitos da APS e como o projeto os atende |
| [Algoritmos](Algoritmos) | Funcionamento detalhado de Bubble Sort, Insertion Sort e Quick Sort |
| [Complexidade](Complexidade) | Melhor caso, caso médio, pior caso e espaço de cada algoritmo |
| [Metodologia](Metodologia) | Geração de dados, cenários, tamanhos, sementes, medições e instrumentação |
| [Resultados](Resultados) | Tabelas completas, interpretação e conclusões a partir do CSV oficial |
| [Gráficos](Graficos) | Os 12 gráficos, por cenário e métrica |
| [Arquitetura e código](Arquitetura-e-codigo) | Estrutura do programa, funções, vetores e validações |
| [Instalação e uso](Instalacao-e-uso) | Requisitos, compilação, menu e linha de comando |
| [Testes e validação](Testes-e-validacao) | Testes de corretude e de contagens, e limitações conhecidas |

## Resumo em números

- 3 algoritmos, 4 cenários, 6 tamanhos e 4 arquivos externos de exemplo: **28 casos**, todos verificados (`OK`), sem empates e sem resultados inválidos.
- Com n = 100.000 aleatório: Bubble Sort 12,45 s, Insertion Sort 0,96 s e Quick Sort 0,0069 s.
- Nos 24 casos internos, o Quick Sort foi o mais rápido em 18, o Bubble Sort em 5 e o Insertion Sort em 1.
- Dados reproduzíveis: a mesma semente (padrão 12345) gera os mesmos dados.

## Por onde começar

- Para **rodar o programa**: [Instalação e uso](Instalacao-e-uso).
- Para **entender os resultados**: [Resultados](Resultados) e [Gráficos](Graficos).
- Para **entender como foi medido**: [Metodologia](Metodologia).
- Para **ler o código**: [Arquitetura e código](Arquitetura-e-codigo).

## Arquivos principais do repositório

| Arquivo | Descrição |
|---|---|
| `src/main.c` | Código-fonte do sistema |
| `tests/test_contagem.c` | Testes de corretude e das contagens |
| `scripts/gerar_graficos.py` | Gera os gráficos a partir do CSV |
| `dados/*.txt` | Quatro arquivos externos de exemplo |
| `resultados/resultados.csv` | Resultados da bateria (28 casos) |
| `resultados/relatorio_completo.txt` | Relatório por tamanho e cenário |
| `graficos/*.png` | Os 12 gráficos |

---

[Objetivo e contexto →](Objetivo-e-contexto)
