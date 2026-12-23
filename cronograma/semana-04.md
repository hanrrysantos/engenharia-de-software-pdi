# Semana 04 — Busca, ordenação, recursão e padrões

**Período:** 13/01/2027 a 19/01/2027  
**Carga planejada:** 18h = 6 sessões de 3h; **1 dia livre**.  
**Pilares:** 2 (ordenação, busca, recursão), 3 (custo), 4 (padrões), 9 (indução, recorrências simples).  
**Observação:** não é preciso forçar técnicas avançadas de programação competitiva.

> As convenções são as mesmas da [semana 1](semana-01.md#como-usar-esta-página). Os exercícios desta semana ficam em `exercicios/semana-04/`.

---

### Sessão 1 — Diagnóstico de busca, ordenação e recursão

**Tempo:** cerca de 45 min de diagnóstico, 45 min de estudo, 70 min de prática e 20 min de registro.

**Diagnóstico (sem IA)**
- Escreva de memória um algoritmo de ordenação qualquer e teste-o em `[5, 2, 9, 1, 5]`.
- Escreva a busca binária de memória, sem olhar a semana 2.
- O que imprime `f(4)`, sendo `int f(int n) { if (n <= 1) return 1; return n * f(n - 1); }`? Desenhe as chamadas empilhadas.
- O que é um algoritmo de ordenação **estável**? Dê um exemplo em que isso importa.

**Estudar**
- O ordenamento por **seleção** e por **inserção**: a ideia, o invariante ("o prefixo `[0, i)` está ordenado") e o custo O(n²).
- Por que o insertion sort é bom em entradas **quase ordenadas**.

**Ler**
- [algs4 — 2.1 Elementary Sorts](https://algs4.cs.princeton.edu/21elementary/)

**Praticar**
1. **(autoral)** Implemente o selection sort e o insertion sort com testes: vazio, 1 elemento, já ordenado, invertido e com repetidos.
2. **(autoral)** Conte comparações e trocas dos dois em uma entrada ordenada, uma aleatória e uma invertida. Os números batem com a teoria?

---

### Sessão 2 — Ordenação e custo: comparar algoritmos

**Tempo:** cerca de 60 min de estudo, 90 min de prática e 30 min de explicação.

**Estudar**
- O **merge sort**: dividir e conquistar, o passo de *merge*, O(n log n) e por que precisa de O(n) de memória extra.
- O **quick sort** em nível conceitual: pivô e partição, e o pior caso O(n²).
- Estabilidade e ordenação *in-place*.
- O que o Java usa: `Arrays.sort` com primitivos usa *Dual-Pivot Quicksort*, e com objetos (e também `Collections.sort`) usa um merge sort adaptativo (TimSort), que é estável. Confirme no Javadoc.

**Ler**
- [algs4 — 2.2 Mergesort](https://algs4.cs.princeton.edu/22mergesort/)
- [algs4 — 2.3 Quicksort](https://algs4.cs.princeton.edu/23quicksort/), só a ideia geral e a partição.
- [Javadoc — Arrays.sort(Object[])](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Arrays.html#sort(java.lang.Object%5B%5D)), que fala de estabilidade.

**Praticar**
1. **(autoral)** Implemente o merge sort com testes.
2. **Experimento:** faça o teste de dobra (semana 2) com insertion sort, merge sort e `Arrays.sort` para n de 10³ a cerca de 10⁶. Monte a tabela e o gráfico.
3. LeetCode 88 — *Merge Sorted Array*, que é o passo de merge isolado.
4. LeetCode 977 — *Squares of a Sorted Array*.

**Explicar sem consultar:** por que o merge sort é O(n log n). Desenhe a árvore de divisões para n = 8 e conte o trabalho por nível.

---

### Sessão 3 — Busca binária com teste de limites

**Tempo:** cerca de 30 min de estudo, 120 min de prática e 30 min de explicação.

**Estudar**
- As variantes **lower bound** (primeiro ≥ x) e **upper bound** (primeiro > x), e como contar ocorrências com elas.
- A busca binária **na resposta**: procurar o menor valor que satisfaz uma condição monotônica.
- Reforce o invariante e os testes de borda da semana 2.

**Ler**
- Revisite a seção de busca binária do algs4 1.1 e as suas notas da semana 2. Faça a **revisão ativa** antes de abrir.

**Praticar**
1. LeetCode 34 — *Find First and Last Position of Element in Sorted Array* (Medium).
2. LeetCode 69 — *Sqrt(x)*: cuidado com o overflow de `mid * mid`.
3. LeetCode 74 — *Search a 2D Matrix* (Medium).
4. **(autoral)** Dado um array ordenado com repetidos, conte as ocorrências de `x` em O(log n). Escreva os testes **antes** do código.
5. **(autoral)** Gere 10 mil arrays aleatórios e compare a sua busca binária com uma busca linear (*teste de propriedade* caseiro). Registre qualquer divergência.

**Explicar sem consultar:** a diferença entre o seu lower bound e o seu upper bound em uma linha de código, e por que essa linha muda o resultado.

---

### Sessão 4 — Recursão: caso base, chamada e pilha

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- Os elementos da recursão: caso base, progresso em direção a ele e a chamada recursiva.
- A **pilha de chamadas**: cada chamada tem seu *frame*, com variáveis locais e endereço de retorno. A `StackOverflowError` aparece quando a pilha estoura.
- Pilar 9: a **indução** matemática como forma de justificar que a recursão está correta.
- Recursão vs iteração, e o custo da Fibonacci ingênua (exponencial) contra a versão com memoização.
- Recorrências simples: `T(n) = T(n−1) + O(1)` resulta em O(n), e `T(n) = 2T(n/2) + O(n)` resulta em O(n log n).

**Ler**
- [Princeton IntroCS — 2.3 Recursion](https://introcs.cs.princeton.edu/java/23recursion/)

**Praticar**
1. LeetCode 509 — *Fibonacci Number*: faça a versão ingênua, conte as chamadas para n = 10, 20 e 30 e depois faça uma versão com memoização.
2. **(autoral)** Faça recursivamente: soma de um array, inversão de uma string, verificação de palíndromo e potência `x^n` em O(log n) (cf. LeetCode 50).
3. **(autoral)** Gere todos os subconjuntos de `[1,2,3]` (introdução a backtracking).
4. **Experimento:** provoque uma `StackOverflowError` com recursão profunda, encontre o `n` aproximado e repita com `-Xss` maior. Explique o que mudou.

**Explicar sem consultar:** desenhe a pilha de chamadas de `soma([3, 1, 4])`, incluindo os retornos.

---

### Sessão 5 — Two pointers, prefix sum e sliding window

**Tempo:** cerca de 40 min de estudo, 110 min de prática e 30 min de explicação.

**Estudar**
- **Two pointers** em array ordenado (pontas convergindo) e com ponteiros de leitura e escrita.
- **Prefix sum:** pré-calcular as somas para responder a "soma de `[i, j]`" em O(1).
- **Sliding window** de tamanho fixo e de tamanho variável, e o critério para expandir e contrair a janela.
- Como reconhecer o padrão pelo enunciado ("subarray contíguo", "par em array ordenado", "várias consultas de intervalo").

**Ler**
- Revise as suas notas de two pointers da semana 1. Não há leitura nova obrigatória.

**Praticar**
1. LeetCode 167 — *Two Sum II*: compare com a versão `HashMap` da semana 3.
2. LeetCode 303 — *Range Sum Query - Immutable*.
3. LeetCode 643 — *Maximum Average Subarray I* (janela fixa).
4. LeetCode 3 — *Longest Substring Without Repeating Characters* (Medium, janela variável).
5. **(autoral)** Dado um array de positivos e um valor `k`, encontre o menor subarray contíguo com soma ≥ `k`. Faça a força bruta e depois a janela.

**Explicar sem consultar:** por que a janela deslizante é O(n), mesmo tendo um `while` dentro de um `for`.

---

### Sessão 6 — Avaliação quinzenal 2: problemas inéditos, explicação e correção

**Tempo:** cerca de 100 min de avaliação, 40 min de correção e 40 min de registro.

Copie [`modelos/avaliacao-quinzenal.md`](../modelos/avaliacao-quinzenal.md) para `diagnosticos/AAAA-MM-DD-quinzenal-2.md`.

**Avaliação (sem IA)**
- Resolva **3 problemas inéditos** (Easy ou Medium) em 30 min cada: um de **busca binária**, um de **recursão** e um de **varredura** (two pointers ou janela).
- Para cada um, registre a complexidade, os casos extremos testados e "o que quebraria a solução".
- Ao final, compare cada um com uma solução de referência (editorial ou discussão). Se a sua errou ou foi pior, **reescreva do zero, sem olhar**, e agende uma variação para D+3.

**Registro:** atualize os níveis dos pilares 2, 3 e 4 em [`progresso.md`](../progresso.md) e faça as revisões pendentes das semanas 2 e 3.

---

## Entregável da semana
Uma estratégia de varredura e uma de busca/recursão resolvidas, com testes e a avaliação quinzenal 2. Inclua também a tabela de dobra dos algoritmos de ordenação.

## Registro de execução
- **Horas previstas / realizadas:** 18h / __ h
- **Evidências (links):**
- **O que expliquei sem consultar:**
- **O que precisei pesquisar:**
- **Uso de IA (nenhum / mentor / acelerador):**
- **Lacunas e pré-requisitos:**
- **Revisões D+1 / D+3 / D+7 / D+14 agendadas:**
- **Nível de domínio antes → depois, com justificativa:**

> Ao iniciar um tema, ajuste profundidade conforme o diagnóstico. Se o diagnóstico mostrar domínio de um tópico, encurte a sessão correspondente e invista o tempo nas lacunas.
