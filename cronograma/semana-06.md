# Semana 06 — Java Core: Collections e APIs

**Período:** 23/12/2026 a 29/12/2026  
**Carga planejada:** 18h = 6 sessões de 3h; **1 dia livre**.  
**Pilares:** 5 (generics, streams, records, datas), 10 (paradigma funcional vs imperativo), 3 (custo das abstrações).  
**Observação:** é a **semana do Natal**. Reduza o escopo se necessário e registre as horas reais. As sessões marcadas como **prioritárias** são as que não devem ser puladas.

> As convenções são as mesmas da [semana 1](semana-01.md#como-usar-esta-página). Os exercícios desta semana ficam em `exercicios/semana-06/`. A miniaplicação de estoque da semana 5 continua.

---

### Sessão 1 — Diagnóstico de generics, Collections e streams

**Tempo:** cerca de 40 min de diagnóstico, 40 min de estudo, 80 min de prática e 20 min de registro.

**Diagnóstico (sem IA)**
- Por que `List<Integer>` não é subtipo de `List<Number>`? E por que `Integer[]` é subtipo de `Number[]`?
- Escreva de memória um método genérico `max` para uma lista de elementos comparáveis.
- Escreva, com stream, "os nomes dos produtos com preço > 100, em ordem alfabética".
- O que é *type erasure*?

**Estudar**
- Classes e métodos genéricos, parâmetros de tipo e por que generics existem (segurança de tipo sem *casts*).
- *Type erasure* e suas consequências (não dá para fazer `new T()` nem `instanceof List<String>`).

**Ler**
- [Oracle Tutorial — Generics](https://docs.oracle.com/javase/tutorial/java/generics/index.html), da introdução até "Generic Methods".

**Praticar**
1. **(autoral)** Crie a classe genérica `Par<A, B>` e o método genérico `<T> T primeiroOuPadrao(List<T> lista, T padrao)`, com testes.
2. **(autoral)** Torne a `PilhaDeInteiros` da semana 3 genérica: `Pilha<T>`. Qual problema aparece ao criar o array interno?

---

### Sessão 2 — Generics e invariância; APIs List/Set/Map ⭐ prioritária

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- **Invariância** dos generics vs **covariância** dos arrays, e a `ArrayStoreException`.
- Tipos limitados (`<T extends Comparable<T>>`) e os curingas `? extends T` (leitura) e `? super T` (escrita): a regra **PECS**.
- Leia as assinaturas reais da API, como `Collections.max`, `List.addAll` e `Collections.copy`.
- Os métodos modernos de `Map` e `List` que você ainda não usou: `replaceAll`, `removeIf`, `Map.entry` e `List.copyOf`.

**Ler**
- Tutorial Generics: "Bounded Type Parameters", "Wildcards" e "Guidelines for Wildcard Use".
- *Effective Java*, itens 28 (listas em vez de arrays) e 31 (curingas limitados).

**Praticar**
1. **Experimento:** provoque uma `ArrayStoreException` com `Object[] arr = new String[1]; arr[0] = 1;` e mostre que o equivalente com `List` nem compila.
2. **(autoral)** Escreva `somaTodos(Collection<? extends Number>)` e `adicionaInteiros(List<? super Integer>)`. Explique por que trocar os curingas quebra cada um.
3. **(autoral)** Escreva o método genérico `<T extends Comparable<? super T>> T max(Collection<? extends T>)` com testes.
4. Explique, linha por linha, a assinatura de `Collections.sort` no Javadoc.

**Explicar sem consultar:** a regra PECS com um exemplo próprio.

---

### Sessão 3 — Comparators e ordenação por critério

**Tempo:** cerca de 40 min de estudo, 110 min de prática e 30 min de explicação.

**Estudar**
- `Comparable` (a ordem natural) vs `Comparator` (uma ordem externa).
- `Comparator.comparing`, `thenComparing`, `reversed`, `nullsFirst` e `comparingInt`.
- O contrato de `compare` e o bug de `return a - b` (overflow).
- A **consistência com equals**: um `TreeSet` ou `TreeMap` usa `compareTo`, e não `equals`.

**Ler**
- [Javadoc — Comparator](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Comparator.html)
- [Javadoc — Comparable](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Comparable.html), o parágrafo "consistent with equals".

**Praticar**
1. **(autoral)** No estoque, ordene por categoria, depois por preço decrescente e depois por nome.
2. **Experimento:** use um `Comparator` que compara **só o preço** em um `TreeSet<Produto>`, adicione dois produtos diferentes com o mesmo preço e explique por que um some.
3. **Experimento:** mostre um caso em que `(a, b) -> a - b` ordena errado (use valores perto de `Integer.MIN_VALUE`).
4. LeetCode 179 — *Largest Number* (Medium, com um comparator não trivial) ou LeetCode 1636 — *Sort Array by Increasing Frequency*.

**Explicar sem consultar:** por que um `TreeSet` pode "perder" elementos que um `HashSet` manteria.

---

### Sessão 4 — Lambdas, funções e streams sem ocultar custo ⭐ prioritária

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- Lambdas e *method references*, e as interfaces funcionais `Function`, `Predicate`, `Supplier`, `Consumer` e `BiFunction`.
- Streams: a origem, as operações **intermediárias** (preguiçosas) e as **terminais**.
- `map`, `filter`, `sorted`, `distinct`, `limit`, `reduce` e `collect`, e os coletores `groupingBy`, `counting`, `toMap` (e a colisão de chaves).
- O **custo**: o stream não é mais rápido que o laço, `sorted` e `distinct` guardam estado, e os efeitos colaterais dentro do stream são um erro. *Parallel streams* só com medição.
- Pilar 10: **imperativo vs declarativo/funcional**, com vantagens e limites, sem eleger um vencedor.

**Ler**
- [Oracle Tutorial — Lambda Expressions](https://docs.oracle.com/javase/tutorial/java/javaOO/lambdaexpressions.html)
- [Javadoc — pacote java.util.stream](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/stream/package-summary.html): as seções "Stream operations and pipelines", "Non-interference" e "Stateless behaviors".

**Praticar**
1. **(autoral)** No estoque, use streams para calcular o valor total do estoque, os produtos agrupados por categoria, o produto mais caro por categoria e a contagem por faixa de preço.
2. **(autoral)** Reescreva 3 soluções das semanas 1 a 3 com stream e compare a legibilidade e o custo de cada uma.
3. **Experimento:** use `peek` para mostrar a ordem *lazy* de execução (um elemento passa por todo o pipeline antes do próximo).
4. **Experimento:** faça `Collectors.toMap` com chave duplicada, leia a exceção e corrija com a função de *merge*.

**Explicar sem consultar:** por que `list.stream().filter(...).count()` não é mais rápido que um `for`, e quando o stream é a melhor escolha mesmo assim.

---

### Sessão 5 — Imutabilidade, records, Optional e datas

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- **Records**: o que geram (construtor, acessores, `equals`/`hashCode`/`toString`), o **construtor compacto** para validação e o fato de serem imutáveis apenas de forma *rasa*.
- `List.of` (imutável) vs `Collections.unmodifiableList` (uma *visão* da lista original) vs `List.copyOf`.
- `Optional`: use como retorno de "pode não existir", **não** como campo nem parâmetro. Use `orElse` vs `orElseGet` vs `orElseThrow`.
- `java.time`: `LocalDate`, `LocalDateTime`, `Instant`, `ZonedDateTime`, `Duration` e `Period`. Saiba por que evitar `Date` e `Calendar`.

**Ler**
- [JEP 395 — Records](https://openjdk.org/jeps/395)
- [Javadoc — Optional](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Optional.html), a *API Note* no início.
- [Oracle Tutorial — Date Time](https://docs.oracle.com/javase/tutorial/datetime/index.html), a seção "Overview" e "Standard Calendar".

**Praticar**
1. **(autoral)** Transforme o `Produto` em `record`, com validação no construtor compacto. O que muda nos testes de equals?
2. **Experimento:** crie um record com um campo `List` e mostre que dá para alterar a lista por fora. Corrija com `List.copyOf`.
3. **Experimento:** mostre que alterar a lista original altera uma `unmodifiableList`, mas não altera uma `List.copyOf`.
4. **(autoral)** Faça `buscarPorCodigo` devolver `Optional<Produto>` e ajuste os chamadores.
5. **(autoral)** Adicione **validade** aos produtos (`LocalDate`) e liste os que vencem nos próximos 30 dias. Teste com uma data fixa injetada (`Clock`), sem usar `LocalDate.now()` no teste.

**Explicar sem consultar:** a diferença entre `orElse(criar())` e `orElseGet(() -> criar())`.

---

### Sessão 6 — Avaliação quinzenal 3: implementação sem Spring ⭐ prioritária

**Tempo:** cerca de 120 min de implementação e 60 min de explicação e registro.

Copie [`modelos/avaliacao-quinzenal.md`](../modelos/avaliacao-quinzenal.md) para `diagnosticos/AAAA-MM-DD-quinzenal-3.md`.

**Avaliação (sem IA)**: implemente uma funcionalidade **nova** no estoque **sem consultar o código das sessões anteriores**. Sugestão: um **relatório de movimentações**, registrando entradas e saídas com data e respondendo "saldo de um produto em uma data" e "top 5 produtos mais movimentados no mês".
- Use pelo menos um record, um `Comparator` composto, um stream com `groupingBy` e um `Optional`.
- Escreva testes, incluindo os casos extremos (sem movimentações, mesma data, produto inexistente).
- No README, registre uma **decisão técnica** (por exemplo, por que guardar movimentações em vez de só o saldo) com a alternativa rejeitada.

**Registro:** atualize os níveis dos pilares 5 e 10 em [`progresso.md`](../progresso.md) e faça as revisões pendentes.

---

## Entregável da semana
A miniaplicação Java testada e uma explicação dos trade-offs (streams vs laços, records, imutabilidade).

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
