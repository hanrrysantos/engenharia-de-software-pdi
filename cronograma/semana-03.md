# Semana 03 — Collections e escolha de estruturas

**Período:** 06/01/2027 a 12/01/2027  
**Carga planejada:** 18h = 6 sessões de 3h; **1 dia livre**.  
**Pilares:** 2 (estruturas), 3 (custo das operações), 5 (API Java), 4 (problemas).

> As convenções são as mesmas da [semana 1](semana-01.md#como-usar-esta-página). Os exercícios desta semana ficam em `exercicios/semana-03/`.

**Leitura base da semana:** [Oracle Tutorial — Collections](https://docs.oracle.com/javase/tutorial/collections/index.html), com as seções *Interfaces* e *Implementations*.

---

### Sessão 1 — Diagnóstico: List, Set e Map em Java

**Tempo:** cerca de 40 min de diagnóstico, 50 min de estudo, 70 min de prática e 20 min de registro.

**Diagnóstico (sem IA)**
- Explique a diferença entre `List`, `Set` e `Map` e dê um exemplo de uso real para cada uma.
- Qual é o custo de `contains` em um `ArrayList` e em um `HashSet`? Por quê?
- **(autoral)** Sem código: você recebe 1 milhão de e-mails e precisa saber quantos são distintos. Qual estrutura você usaria e por quê?
- Escreva de memória o código que conta quantas vezes cada palavra aparece em uma frase.

**Estudar**
- A hierarquia `Collection` → `List`/`Set`/`Queue`, e `Map` à parte.
- A diferença entre **interface** e **implementação**, e por que declarar `List<String> x = new ArrayList<>()`.
- Os wrappers (`Integer`) e o autoboxing: por que não existe `List<int>`.

**Ler**
- Tutorial Collections: [Interfaces](https://docs.oracle.com/javase/tutorial/collections/interfaces/index.html), as seções *Collection*, *List*, *Set* e *Map*.

**Praticar**
1. **(autoral)** Crie uma `List`, um `Set` e um `Map` com os mesmos 10 nomes, com repetições. Imprima os três e explique as diferenças de ordem e de tamanho.
2. LeetCode 217 — *Contains Duplicate*, agora com `HashSet`. Compare com as versões da semana 1.

---

### Sessão 2 — ArrayList vs arrays: operações e decisões

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- `ArrayList` por dentro: um array interno, **capacidade** vs `size()`, crescimento automático e custo **amortizado** de `add` no fim.
- O custo de `add(0, x)`, `remove(0)`, `get(i)` e `contains`.
- A armadilha de `remove(int índice)` vs `remove(Object o)` em uma `List<Integer>`.
- A `ConcurrentModificationException` ao remover dentro de um `for-each`, e as alternativas `Iterator.remove()` e `removeIf`.
- `List.of` (imutável), `Arrays.asList` (tamanho fixo) e `new ArrayList<>(...)` (mutável).

**Ler**
- [Javadoc — ArrayList](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/ArrayList.html): leia o parágrafo inicial, que fala de custo e capacidade.
- [Javadoc — List](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/List.html), a seção "Unmodifiable Lists".

**Praticar**
1. **Experimento:** meça 100 mil `add(x)` no fim contra 100 mil `add(0, x)` em um `ArrayList`. Explique a diferença.
2. **Experimento:** em uma `List<Integer>` com `[10, 20, 30]`, chame `remove(1)` e depois `remove(Integer.valueOf(10))`. Registre o resultado de cada um.
3. **Experimento:** reproduza a `ConcurrentModificationException` e corrija de duas formas.
4. **(autoral)** Remova todos os números negativos de uma lista **sem** criar uma lista nova e sem exceção.
5. LeetCode 118 — *Pascal's Triangle* (`List<List<Integer>>`).

**Explicar sem consultar:** por que `add` no fim é "O(1) amortizado" mesmo que às vezes custe O(n).

---

### Sessão 3 — HashSet: unicidade e pertencimento

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- A ideia de **tabela hash**: `hashCode` → índice do *bucket* → `equals` para confirmar.
- Por que `contains` custa O(1) em média, e quando degrada (muitas colisões).
- A ordem: `HashSet` não tem ordem garantida, `LinkedHashSet` mantém a ordem de inserção e `TreeSet` mantém os elementos ordenados (O(log n)).
- As operações de conjunto `addAll`, `retainAll` e `removeAll` (união, interseção e diferença, que vêm do pilar 9).
- A prévia do problema da semana 5: o que acontece se um objeto **mutável** muda depois de entrar no `HashSet`?

**Ler**
- [Javadoc — HashSet](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashSet.html) e [TreeSet](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/TreeSet.html), os parágrafos iniciais.
- [Open Data Structures — capítulo 5, Hash Tables](https://opendatastructures.org/), seção 5.1 (*ChainedHashTable*).

**Praticar**
1. LeetCode 349 — *Intersection of Two Arrays*.
2. LeetCode 202 — *Happy Number*: use o `Set` para detectar um ciclo.
3. LeetCode 128 — *Longest Consecutive Sequence* (Medium; desafio opcional).
4. **Experimento:** adicione uma `ArrayList` a um `HashSet<List<Integer>>`, altere a lista e chame `contains`. Explique o resultado.
5. **(autoral)** Compare o tempo de `contains` em `ArrayList`, `HashSet` e `TreeSet` com 10⁵ elementos e 10⁵ buscas.

**Explicar sem consultar:** desenhe uma tabela hash de 8 buckets e insira 5 números usando `x % 8`, incluindo uma colisão.

---

### Sessão 4 — HashMap: frequência e associações

**Tempo:** cerca de 40 min de estudo, 110 min de prática e 30 min de explicação.

**Estudar**
- `put`, `get` (retorna `null` se a chave não existe), `getOrDefault`, `containsKey`, `merge` e `computeIfAbsent`.
- Percorrer o mapa com `entrySet()` em vez de `keySet()` + `get`.
- Os padrões **frequência** (`Map<T, Integer>`), **agrupamento** (`Map<K, List<V>>`) e **índice** (`Map<valor, posição>`).
- `HashMap`, `LinkedHashMap` e `TreeMap`: ordem e custo de cada um.

**Ler**
- [Javadoc — Map](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Map.html): os métodos `merge`, `computeIfAbsent` e `getOrDefault`.
- [Javadoc — HashMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/HashMap.html), o parágrafo sobre desempenho e *load factor*.

**Praticar**
1. LeetCode 1 — *Two Sum* com `HashMap`. Compare com a força bruta da semana 2: tempo, espaço e o que muda se houver duplicatas.
2. LeetCode 242 — *Valid Anagram* com `Map`. Quando o `Map` é melhor que `int[26]`? (Pense em Unicode.)
3. LeetCode 49 — *Group Anagrams* (Medium; padrão de agrupamento).
4. LeetCode 290 — *Word Pattern* ou 205 — *Isomorphic Strings*.
5. **(autoral)** Dado um texto, retorne as 3 palavras mais frequentes, com desempate alfabético.

**Explicar sem consultar:** escreva em 4 linhas a diferença entre `map.get(k) + 1` e `map.merge(k, 1, Integer::sum)` quando a chave não existe.

---

### Sessão 5 — Deque/ArrayDeque para pilha e fila

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- Pilha (LIFO) e fila (FIFO): conceito e casos de uso, como "desfazer", parênteses, BFS e processamento em ordem.
- A interface `Deque`: `push`/`pop`/`peek` para pilha e `offer`/`poll`/`peek` para fila. Diferencie os métodos que lançam exceção dos que retornam `null`.
- Por que o Javadoc recomenda `ArrayDeque` em vez de `Stack` (legado e sincronizado) e de `LinkedList`.
- O `ArrayDeque` não aceita `null`.

**Ler**
- [Javadoc — Deque](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Deque.html): as tabelas de métodos equivalentes de pilha e fila.
- [algs4 — 1.3 Bags, Queues, and Stacks](https://algs4.cs.princeton.edu/13stacks/)

**Praticar**
1. LeetCode 20 — *Valid Parentheses*.
2. LeetCode 1047 — *Remove All Adjacent Duplicates In String*.
3. LeetCode 232 — *Implement Queue using Stacks*: analise o custo amortizado.
4. LeetCode 155 — *Min Stack*.
5. **(autoral)** Implemente uma pilha didática própria, `PilhaDeInteiros`, com array e crescimento, com testes para pilha vazia e para o crescimento.

**Explicar sem consultar:** simule a pilha passo a passo para `"{[()]}("`.

---

### Sessão 6 — Revisão de casos e miniavaliação de escolha de estrutura

**Tempo:** cerca de 40 min de revisão, 90 min de miniavaliação e 50 min de registro.

**Revisão ativa:** monte de memória uma tabela com as estruturas `int[]`, `ArrayList`, `HashSet`, `TreeSet`, `HashMap` e `ArrayDeque` nas linhas e as colunas acesso por índice, busca, inserção, remoção, ordem e quando usar. Só depois confira na documentação.

**Miniavaliação (sem IA).** Para cada cenário, escolha a estrutura, justifique e cite uma alternativa rejeitada:
1. Histórico de páginas visitadas com "voltar".
2. Verificar se um CPF já foi cadastrado, com milhões de registros.
3. Ranking de jogadores ordenado por pontuação.
4. Fila de impressão.
5. Contar acessos por IP em um log.

Em seguida, resolva **1 problema inédito** (Easy ou Medium) que exija `Map` ou `Set`, com README completo.

**Registro:** use [`modelos/decisao-tecnica.md`](../modelos/decisao-tecnica.md) para **um** dos cenários, preencha o registro abaixo e agende as revisões.

---

## Entregável da semana
Um problema novo resolvido com Map/Set e a justificativa comparada a uma alternativa. Inclua também a tabela de estruturas feita de memória e corrigida.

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
