# Semana 02 — Complexidade: primeiro olhar sobre Big O

**Período:** 30/12/2026 a 05/01/2027  
**Carga planejada:** 18h = 6 sessões de 3h; **1 dia livre**.  
**Pilares:** 3 (complexidade), 2 (busca), 4 (problemas), 9 (crescimento de funções, somatórios, logaritmos).  
**Observação:** é a **semana do Ano-Novo**. Se precisar reduzir, priorize as sessões 3, 5 e 6 e registre as horas reais.

> As convenções (pastas, README por exercício, política de IA) são as mesmas da [semana 1](semana-01.md#como-usar-esta-página). Os exercícios desta semana ficam em `exercicios/semana-02/`.

---

### Sessão 1 — Retomar fraquezas da semana 1; rastrear exemplos

**Tempo:** cerca de 30 min de diagnóstico, 30 min de revisão, 90 min de prática e 30 min de registro.

**Diagnóstico de complexidade (sem IA).** Use [`modelos/diagnostico.md`](../modelos/diagnostico.md).
- Para cada trecho, diga **quantas vezes** a linha marcada executa em função de `n`:
  ```java
  // A
  for (int i = 0; i < n; i++)
      for (int j = 0; j < n; j++) x++;          // ← quantas vezes?
  // B
  for (int i = 0; i < n; i++)
      for (int j = i + 1; j < n; j++) x++;      // ← quantas vezes?
  // C
  for (int i = 1; i < n; i *= 2) x++;           // ← quantas vezes?
  ```
- O que significa dizer que um algoritmo é O(n)? Responda com suas palavras, mesmo que de forma imprecisa.

**Revisão ativa:** releia o campo "Lacunas" da semana 1 e escolha 2 exercícios que deram trabalho. Refaça os dois **sem olhar** a solução antiga e com uma entrada diferente.

**Praticar**
1. LeetCode 1480 — *Running Sum of 1d Array*.
2. LeetCode 724 — *Find Pivot Index*: primeiro com laços aninhados, depois em uma passada.
3. Rastreie as duas versões do exercício 2 com o debugger para `[1, 7, 3, 6, 5, 6]` e conte as iterações de cada uma.

---

### Sessão 2 — Contar operações e crescimento de funções

**Tempo:** cerca de 60 min de estudo, 90 min de prática e 30 min de explicação.

**Estudar**
- O modelo de custo: contar operações básicas em vez de medir segundos.
- Pilar 9: as funções 1, log n, n, n log n, n², 2ⁿ. Para cada uma, monte uma tabela com n = 10, 100, 1.000 e 10⁶.
- Pilar 9: os somatórios `1 + 2 + … + n = n(n+1)/2` e `1 + 2 + 4 + … + 2ᵏ = 2ᵏ⁺¹ − 1`, e o logaritmo como "quantas vezes divido por 2 até chegar a 1".
- Laços "triangulares" (o trecho B do diagnóstico) e laços que dobram ou dividem por 2 (o trecho C).

**Ler**
- [Algorithms, 4ª ed. (Sedgewick & Wayne) — 1.4 Analysis of Algorithms](https://algs4.cs.princeton.edu/14analysis/)
- [Open Data Structures (Java) — capítulo 1, seção "Asymptotic Notation"](https://opendatastructures.org/), gratuito.

**Praticar**
1. **(autoral)** Escreva uma planilha ou um programa que imprima a tabela das 6 funções para vários `n`. A partir de que `n` a função 2ⁿ passa de 10⁹?
2. **(autoral)** Para cada trecho do diagnóstico, prove a contagem com o somatório e confirme com um contador no código para n = 10, 100 e 1.000.
3. **(autoral)** Um laço `for (i = n; i > 0; i /= 3)`: quantas iterações? Generalize para "dividir por k".

**Explicar sem consultar:** por que a busca binária faz cerca de 20 comparações em 1 milhão de elementos.

---

### Sessão 3 — Notação Big O: regras e aplicação às soluções da semana 1

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de registro.

**Estudar**
- O significado informal de O, Ω e Θ, com foco em O como **limite superior** do crescimento.
- As regras: descartar constantes, manter o termo dominante, somar etapas sequenciais e multiplicar etapas aninhadas.
- **Melhor, pior e caso médio:** por que a busca linear é O(1) no melhor caso e O(n) no pior.
- Complexidade de **espaço**: memória auxiliar vs memória da entrada.
- O custo das operações que você já usa: `charAt` O(1), `substring` O(k), `String +` em laço, `Arrays.sort` O(n log n).

**Ler**
- Continuação da seção 1.4 do *Algorithms* (algs4): "Order-of-growth classifications".
- [Javadoc — Arrays.sort](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Arrays.html#sort(int%5B%5D)), que informa o algoritmo usado e o custo.

**Praticar**
1. Volte a **6 READMEs da semana 1** e preencha (ou corrija) a complexidade de tempo e de espaço, com uma justificativa de uma ou duas frases.
2. LeetCode 1 — *Two Sum*: só a força bruta, com análise. A versão com `HashMap` fica para a semana 3, mas anote qual seria a ideia.
3. **(autoral)** Escreva dois métodos que verificam se um array tem duplicatas: um O(n²) e outro O(n log n) usando ordenação. Qual usa mais memória? Ordenar altera a entrada?

**Explicar sem consultar:** por que O(2n) e O(n) são a mesma classe, e mesmo assim uma constante pode importar na prática.

---

### Sessão 4 — Tempo vs espaço: laços simples e aninhados; medição empírica

**Tempo:** cerca de 40 min de estudo, 110 min de experimento e 30 min de registro.

**Estudar**
- A diferença entre **medir** (o tempo em uma máquina) e **analisar** (o crescimento): a medição sugere, a análise justifica.
- O **teste de dobra**: dobrar `n` e observar a razão entre os tempos (cerca de 2× indica linear, cerca de 4× indica quadrático).
- As armadilhas de medição: aquecimento da JVM (JIT), coleta de lixo, uma medição única e a impressão dentro do laço medido.
- O trade-off clássico de **gastar memória para ganhar tempo**, como o vetor de frequência da semana 1.

**Ler**
- algs4 1.4, partes "Observations" e "doubling ratio experiments".
- [Javadoc — System.nanoTime](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/System.html#nanoTime()), em especial o que ele garante e o que não garante.

**Praticar (experimento principal)**
1. **(autoral)** Implemente "contar pares (i, j) com `a[i] + a[j] == alvo`" em O(n²) e "detectar duplicata" em O(n log n), por ordenação. Rode o teste de dobra para n = 1.000, 2.000, 4.000… até cerca de 5 s. Faça 5 repetições por `n` e descarte as 2 primeiras.
2. Monte uma tabela com n, o tempo médio e a razão em relação ao `n` anterior. A razão bate com a análise? Explique as diferenças.
3. **(autoral)** Compare a contagem de letras com `int[26]` contra laços aninhados para strings de 10³ a 10⁵ caracteres.

**Explicar sem consultar:** por que um experimento **não prova** a complexidade, e o que ele pode revelar que a análise esconde.

---

### Sessão 5 — Busca linear e binária (pré-condições da binária)

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- A busca binária e sua **pré-condição**: o array precisa estar ordenado. O que acontece se não estiver?
- O **invariante**: "se o alvo existe, ele está em `[lo, hi]`". Use-o para escolher entre `<` e `<=` e entre `mid` e `mid ± 1`.
- O cálculo `mid = lo + (hi - lo) / 2` e por que `(lo + hi) / 2` pode estourar `int`.
- O retorno de `Arrays.binarySearch` quando o valor não existe: `-(ponto de inserção) - 1`.
- Por que ordenar e depois buscar uma única vez é pior que uma busca linear: O(n log n) contra O(n).

**Ler**
- [algs4 — 1.1 Programming Model, seção "Binary search"](https://algs4.cs.princeton.edu/11model/)
- [Javadoc — Arrays.binarySearch(int[], int)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Arrays.html#binarySearch(int%5B%5D,int))

**Praticar**
1. LeetCode 704 — *Binary Search*. Escreva o invariante como comentário **antes** do código.
2. LeetCode 35 — *Search Insert Position*.
3. LeetCode 278 — *First Bad Version*: a busca binária sobre uma condição, e não sobre um valor.
4. **(autoral)** Teste a sua busca binária com o array vazio, 1 elemento, o alvo no primeiro e no último índice, o alvo ausente menor que todos e maior que todos, e elementos repetidos. Qual índice ela devolve com repetidos?
5. **Experimento:** chame a busca binária em um array **não ordenado** e registre um caso em que ela dá a resposta errada.

**Explicar sem consultar:** desenhe as iterações da busca binária para `[1,3,5,7,9,11]` procurando o 8.

---

### Sessão 6 — Avaliação quinzenal 1: desafio inédito + explicação

**Tempo:** cerca de 90 min de avaliação, 50 min de revisão e 40 min de registro.

Copie [`modelos/avaliacao-quinzenal.md`](../modelos/avaliacao-quinzenal.md) para `diagnosticos/AAAA-MM-DD-quinzenal-1.md`.

**Avaliação (sem IA nem consulta a soluções; documentação oficial permitida)**
- Escolha **2 problemas que você nunca viu**: um de arrays e um de strings, nível Easy no LeetCode ou na categoria *Iniciante* do beecrowd. Se possível, peça a outra pessoa que escolha.
- Para cada um, com 30 min: entrada e saída, casos extremos, código, testes e **complexidade com justificativa**.
- Depois, explique por escrito, sem olhar o código, por que a solução funciona e qual entrada a quebraria.

**Revisão:** faça as revisões D+7 dos tópicos da semana 1 marcados em `revisoes/`.

**Registro:** preencha a avaliação quinzenal, atualize os níveis dos pilares 1, 2, 3 e 4 em [`progresso.md`](../progresso.md) e o registro abaixo.

---

## Entregável da semana
Duas análises de complexidade com experimento de dobra (sessão 4) e a avaliação quinzenal 1.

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
