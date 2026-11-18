# Objetivo e contexto

## Objetivo

Desenvolver em C um sistema que compare algoritmos de ordenação de forma confiável e reproduzível. O sistema ordena os mesmos dados com **Bubble Sort**, **Insertion Sort** e **Quick Sort** e mede, para cada um, o tempo de execução, o número de comparações e o número de movimentações. Cada ordenação é verificada automaticamente.

## Contexto acadêmico

O projeto atende a uma APS (atividade prática supervisionada) que exige um sistema em C para comparar pelo menos três algoritmos de ordenação, com:

- dados **externos** (lidos de arquivo) e **internos** (gerados pelo programa);
- **tamanhos** de entrada diferentes;
- **cenários de ordenação** diferentes.

O escopo é fixo: três algoritmos, linguagem C e execução no Windows com GCC.

## Como o projeto atende aos requisitos

| Requisito da APS | Como é atendido | Onde ver |
|---|---|---|
| Pelo menos 3 algoritmos | Bubble Sort, Insertion Sort e Quick Sort | [Algoritmos](Algoritmos) |
| Dados externos | Carga de arquivos `.txt` (opção 1 do menu) e 4 arquivos de exemplo em `dados/` | [Instalação e uso](Instalacao-e-uso) |
| Dados internos | Geração de dados aleatórios, ordenados, inversos e quase-ordenados | [Metodologia](Metodologia) |
| Tamanhos diferentes | 1.000, 5.000, 10.000, 20.000, 50.000 e 100.000 na bateria; de 1 a 100.000 no menu | [Metodologia](Metodologia) |
| Cenários de ordenação | Aleatório, ordenado, inverso e quase-ordenado | [Metodologia](Metodologia) |
| Comparação de desempenho | Tempo, comparações e movimentações, com vencedor, empates e resultados inválidos identificados | [Resultados](Resultados) |
| Resultados confiáveis | Verificação de cada saída, mediana de várias execuções e dados reproduzíveis por semente | [Testes e validação](Testes-e-validacao) |

## O que o projeto entrega

- O programa (`src/main.c`), com menu interativo e modo de linha de comando.
- Os resultados oficiais: `resultados/resultados.csv` e `resultados/relatorio_completo.txt`, gerados pela própria bateria de testes.
- Doze gráficos (`graficos/`) gerados a partir do CSV oficial.
- Testes automatizados de corretude e das contagens (`tests/test_contagem.c`).
- Esta documentação.

---

[← Início](Home) | [Algoritmos →](Algoritmos)
