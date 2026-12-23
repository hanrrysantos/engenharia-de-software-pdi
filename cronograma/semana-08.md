# Semana 08 — Concorrência e performance

**Período:** 10/02/2027 a 16/02/2027  
**Carga planejada:** 18h = 6 sessões de 3h; **1 dia livre**.  
**Pilares:** 6 (concorrência), 3 (medição vs análise), 9 (lei de Amdahl, percentis).

> As convenções são as mesmas da [semana 1](semana-01.md#como-usar-esta-página). Os experimentos desta semana ficam em `exercicios/semana-08/`.

**Leitura base:** [Oracle Tutorial — Concurrency](https://docs.oracle.com/javase/tutorial/essential/concurrency/index.html). **Livro de apoio:** *Java Concurrency in Practice*, de Brian Goetz, capítulos 1 a 3 e 6 a 8.

---

### Sessão 1 — Diagnóstico: concorrência vs paralelismo vs assincronismo

**Tempo:** cerca de 40 min de diagnóstico, 60 min de estudo, 60 min de prática e 20 min de registro.

**Diagnóstico (sem IA)**
- Defina concorrência, paralelismo e assincronismo, com um exemplo de cada que não seja de computação.
- Duas threads executam `contador++` 1 milhão de vezes cada. Qual é o resultado esperado e qual é o provável? Por quê?
- O que `synchronized` garante?
- Para que serve um *thread pool*?

**Estudar**
- Criar threads com `Thread`, `Runnable`, `start()` vs `run()`, `join()` e `sleep`.
- Os estados de uma thread (NEW, RUNNABLE, BLOCKED, WAITING, TERMINATED), que você já viu no `jstack` da semana 7.
- CPU-bound vs IO-bound.

**Ler**
- Tutorial Concurrency: "Processes and Threads", "Thread Objects", "Sleep", "Join".

**Praticar**
1. **(autoral)** Crie 4 threads que imprimem seus nomes e veja que a ordem varia entre as execuções.
2. **Experimento:** chame `run()` no lugar de `start()` e explique o que muda.
3. **(autoral)** Divida a soma de um array de 10⁸ elementos entre N threads (N = 1, 2, 4, 8) e meça o tempo. O ganho é linear?

---

### Sessão 2 — Race condition reproduzível ⭐

**Tempo:** cerca de 40 min de estudo, 110 min de experimento e 30 min de explicação.

**Estudar**
- **Race condition**: as operações *read-modify-write* (`x++` são 3 passos) e *check-then-act* (`if (!map.containsKey(k)) map.put(...)`).
- **Atomicidade**, **visibilidade** e **ordenação**: os três problemas distintos.
- Seção crítica e exclusão mútua.

**Ler**
- Tutorial Concurrency: "Synchronization", incluindo "Thread Interference" e "Memory Consistency Errors".
- OSTEP, capítulo 26, a seção sobre o problema de dados compartilhados.

**Experimentos**
1. **(autoral)** Faça um contador compartilhado com 2 a 8 threads e 10⁶ incrementos cada. Rode 10 vezes e registre os resultados. Use `javap -c` para mostrar que `count++` vira várias instruções.
2. **(autoral)** Reproduza o *check-then-act* com um `HashMap` compartilhado e veja a perda de atualizações ou o estado inconsistente.
3. **Experimento de visibilidade:** uma thread em laço `while (!parar)`, com outra mudando `parar = true` sem `volatile`. Ela para? Registre o resultado e explique por que ele **não é garantido** em nenhum dos dois sentidos.

**Explicar sem consultar:** por que um teste que "passou 100 vezes" não prova que o código concorrente está correto.

---

### Sessão 3 — Sincronização, atomicidade e locks ⭐

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- `synchronized` (em método e em bloco) e o monitor do objeto.
- `volatile`: garante visibilidade, **não** atomicidade.
- `AtomicInteger`/`AtomicLong` e a operação CAS (*compare-and-set*) em nível conceitual.
- `ReentrantLock` (`tryLock`, timeout) vs `synchronized`.
- **Deadlock**: as 4 condições e a prevenção pela ordem fixa de aquisição dos locks.
- As coleções concorrentes: `ConcurrentHashMap` (`merge`, `compute`), e por que `Collections.synchronizedMap` não resolve o *check-then-act*.

**Ler**
- Tutorial Concurrency: "Atomic Access", "Liveness", "Lock Objects", "Atomic Variables", "Concurrent Collections".
- [Javadoc — ConcurrentHashMap](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ConcurrentHashMap.html)

**Praticar**
1. **(autoral)** Corrija o contador da sessão 2 de 3 formas (`synchronized`, `AtomicInteger` e `ReentrantLock`) e meça o custo de cada uma.
2. **(autoral)** Corrija o *check-then-act* com `ConcurrentHashMap.merge` ou `computeIfAbsent`.
3. **Experimento:** provoque um deadlock com duas contas bancárias transferindo uma para a outra (use a `ContaBancaria` da semana 5). Detecte-o com `jstack` e corrija ordenando os locks pelo id.

**Explicar sem consultar:** a diferença entre `volatile` e `AtomicInteger`, e um caso em que `volatile` basta.

---

### Sessão 4 — Executors, pools e limites de recursos

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- `ExecutorService`, `Executors.newFixedThreadPool`, `submit`, `Future`, `invokeAll` e o desligamento correto (`shutdown`, `awaitTermination`).
- O tamanho do pool: CPU-bound (cerca do número de núcleos) vs IO-bound (mais threads). Use `Runtime.availableProcessors()`.
- **Filas limitadas** e as políticas de rejeição, e por que um pool ilimitado pode derrubar a aplicação.
- `CompletableFuture` como introdução à composição assíncrona.
- **Virtual threads** (Java 21): o que mudam para cargas IO-bound e o que não mudam.

**Ler**
- Tutorial Concurrency: "Executors", "Thread Pools".
- [Javadoc — ThreadPoolExecutor](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/concurrent/ThreadPoolExecutor.html): a seção "Queuing" e "Rejected tasks".
- [JEP 444 — Virtual Threads](https://openjdk.org/jeps/444), as seções "Summary", "Goals" e "Motivation".

**Praticar**
1. **(autoral)** Simule 200 "chamadas externas" com `Thread.sleep(100)`, primeiro sequencialmente, depois com pools de 4, 16 e 64 threads e por fim com `Executors.newVirtualThreadPerTaskExecutor()`. Monte a tabela de tempos.
2. **(autoral)** Repita o exercício com uma tarefa **CPU-bound** (por exemplo, contar primos). Os resultados mudam de forma diferente? Explique.
3. **Experimento:** crie um `ThreadPoolExecutor` com fila de tamanho 10, submeta 100 tarefas e observe a rejeição. Troque a política para `CallerRunsPolicy`.
4. **(autoral)** Encadeie 3 etapas com `CompletableFuture` (buscar, transformar, salvar) e trate a exceção de uma delas.

**Explicar sem consultar:** por que "mais threads" não significa "mais rápido" para tarefas CPU-bound.

---

### Sessão 5 — Throughput e latência com medição cuidadosa

**Tempo:** cerca de 50 min de estudo, 100 min de experimento e 30 min de explicação.

**Estudar**
- **Throughput** (operações por segundo) vs **latência** (tempo por operação), e os **percentis** p50, p95 e p99 em vez da média.
- Pilar 9: a **lei de Amdahl** e o limite de ganho quando parte do trabalho é sequencial.
- As armadilhas dos *microbenchmarks*: warm-up, eliminação de código morto pelo JIT, GC e variação de CPU. Por isso existe o **JMH**.
- *Profiling* em nível introdutório: o JFR (*Java Flight Recorder*) e o JDK Mission Control.

**Ler**
- [OpenJDK JMH](https://github.com/openjdk/jmh): o README e os exemplos `JMHSample_01` a `JMHSample_09` (pasta `jmh-samples`).
- [JFR com jcmd](https://docs.oracle.com/en/java/javase/21/docs/specs/man/jcmd.html), o comando `JFR.start`.

**Experimentos**
1. **(autoral)** Com JMH, compare `ArrayList` vs `LinkedList` em percorrer e em `get(i)`, e `synchronized` vs `AtomicInteger` sob contenção. Compare os números com as suas medições manuais da semana 2.
2. **(autoral)** Meça a latência de 10.000 tarefas no pool da sessão 4 e calcule p50, p95, p99 e o máximo. Por que a média esconde o problema?
3. Grave um JFR do experimento CPU-bound e encontre o método mais quente.
4. Calcule pela lei de Amdahl o ganho máximo da soma paralela da sessão 1 e compare com o que você mediu.

**Explicar sem consultar:** por que um microbenchmark com `System.nanoTime()` pode dar resultados enganosos.

---

### Sessão 6 — Avaliação quinzenal 4: experimento e defesa técnica

**Tempo:** cerca de 100 min de experimento e 80 min de defesa e registro.

Copie [`modelos/avaliacao-quinzenal.md`](../modelos/avaliacao-quinzenal.md) para `diagnosticos/AAAA-MM-DD-quinzenal-4.md`.

**Avaliação (sem IA, com documentação permitida):** implemente **do zero** um "contador de acessos por URL" concorrente. Várias threads leem linhas de log e incrementam a contagem.
1. Faça primeiro uma versão **ingênua** com `HashMap` e demonstre o erro (contagem errada ou exceção).
2. Corrija e justifique a escolha (`ConcurrentHashMap` com `merge`, lock ou outra estratégia).
3. Meça o throughput com 1, 2, 4 e 8 threads.
4. Escreva a **defesa técnica** usando [`modelos/decisao-tecnica.md`](../modelos/decisao-tecnica.md): o risco, a correção, o limite do ganho e as alternativas rejeitadas.

**Registro:** atualize os níveis do pilar 6 em [`progresso.md`](../progresso.md).

---

## Entregável da semana
Um experimento concorrente com explicação do risco, da correção e do limite.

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
