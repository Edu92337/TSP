# Caixeiro Viajante (TSP) com Iterated Local Search

Heurística em C++ para o Problema do Caixeiro Viajante simétrico: dado um conjunto de cidades e as distâncias entre elas, encontrar o ciclo de menor custo que visita cada cidade exatamente uma vez.

O programa lê instâncias no formato [TSPLIB](http://comopt.ifi.uni-heidelberg.de/software/TSPLIB95/) e usa ILS (*Iterated Local Search*) com múltiplos reinícios. Em um benchmark com 68 instâncias de 14 a 535 cidades, atingiu o valor ótimo em 57 (veja [Resultados](#resultados)).

## Como usar

Requisitos: Linux, `g++` (testado com a versão 13) e `make`.

```bash
make
./tsp instancias/berlin52.tsp
```

Saída:

```
Tempo: 0.291989 segundos
Custo: 7542
```

Cada execução do programa roda o algoritmo 10 vezes:

- **Tempo** é a média das 10 rodadas; a espera total é cerca de 10 vezes esse valor.
- **Custo** é o da última rodada, não a média nem o melhor das 10.

A semente aleatória vem do relógio, então os resultados podem variar entre execuções.

### Instâncias

Os arquivos `.tsp` ficam em `instancias/`. O script `instancias_dowload.sh` foi feito para baixá-los, mas o servidor que ele usa (`softlib.rice.edu`) respondia 404 em dezembro de 2026. Como alternativa, há um espelho da TSPLIB em [mastqe/tsplib](https://github.com/mastqe/tsplib).

Tipos de distância aceitos: `EUC_2D`, `CEIL_2D`, `GEO`, `ATT` e `EXPLICIT` (matriz completa ou triangular). A instância precisa ter pelo menos 6 cidades.

### Benchmark

```bash
bash runBenchmark.sh
```

Compila o projeto, executa todas as instâncias de `instancias/` e acrescenta os resultados ao final de `output.txt`, sem apagar os anteriores. Com as 68 instâncias, leva cerca de 16 horas; as maiores (`ali535`, `att532`) levam quase 3 horas cada.

## Como funciona

Cada rodada faz 50 reinícios. Em cada um:

1. **Construção:** parte de 3 cidades aleatórias e adiciona as demais uma a uma. As inserções possíveis são ordenadas por custo, e a escolha é sorteada entre as melhores; o tamanho desse grupo também é aleatório. A cidade escolhida entra no fim da sequência.
2. **Busca local (RVND):** aplica as vizinhanças abaixo em ordem aleatória, sempre com o melhor movimento de cada uma. Quando há melhora, todas voltam a ser candidatas; a busca termina quando nenhuma melhora a solução.
3. **Perturbação:** troca de posição dois trechos disjuntos da melhor solução, de tamanho aleatório (de 2 até cerca de 10% das cidades), e volta ao passo 2.

O reinício termina após uma sequência de iterações sem melhora: `n` para instâncias com menos de 150 cidades e `n/2` para as demais. A melhor solução entre os 50 reinícios é a resposta.

| Vizinhança | Movimento |
|---|---|
| Swap | Troca duas cidades de posição |
| 2-opt | Remove duas arestas e inverte o trecho entre elas |
| Reinsertion | Move uma cidade para outra posição |
| Or-opt-2 | Move um bloco de 2 cidades consecutivas |
| Or-opt-3 | Move um bloco de 3 cidades consecutivas |

O custo de cada movimento é calculado em O(1), apenas pela diferença entre as arestas removidas e as adicionadas.

Os parâmetros (50 reinícios, limite de iterações e 10 rodadas) estão definidos em `src/Solucao/main.cpp`.

## Resultados

Das 68 instâncias, 57 chegaram ao ótimo. As outras 11:

| Instância | Custo obtido | Ótimo | Gap | Tempo médio (s) |
|---|---:|---:|---:|---:|
| rat195 | 2326 | 2323 | 0,13% | 20,9 |
| gil262 | 2380 | 2378 | 0,08% | 58,9 |
| lin318 | 42091 | 42029 | 0,15% | 129,9 |
| linhp318 | 42050 | 41345 | 1,71%* | 132,1 |
| rd400 | 15282 | 15281 | 0,01% | 331,6 |
| gr431 | 171649 | 171414 | 0,14% | 482,1 |
| pcb442 | 50927 | 50778 | 0,29% | 416,4 |
| d493 | 35037 | 35002 | 0,10% | 744,8 |
| att532 | 27730 | 27686 | 0,16% | 988,1 |
| ali535 | 202431 | 202339 | 0,05% | 1008,4 |
| si535 | 48469 | 48450 | 0,04% | 591,1 |

\* A `linhp318` exige uma aresta fixa, restrição que o programa ignora. O problema resolvido é, portanto, outro, e o gap não é comparável.

Os resultados completos estão em `output.txt` e em `benchmarck.pdf`. Os valores ótimos vêm da lista do espelho [mastqe/tsplib](https://github.com/mastqe/tsplib/blob/master/solutions).

## Estrutura

```
├── Makefile
├── runBenchmark.sh              # executa todas as instâncias
├── instancias_dowload.sh        # download das instâncias
├── output.txt                   # resultados do benchmark
├── benchmarck.pdf               # tabela de resultados
├── instancias/                  # arquivos .tsp
├── src/
│   ├── Data/                    # leitura da TSPLIB e matriz de distâncias
│   └── Solucao/
│       ├── main.cpp             # parâmetros e medição de tempo
│       ├── iterated_local_search.*  # construção, busca local, perturbação e ILS
│       └── solucao.*            # sequência de cidades e custo
└── utils/
    ├── auxiliares.hpp           # funções de apoio à construção e à perturbação
    └── dsu.cpp                  # union-find e árvore geradora mínima (ainda não usado)
```
