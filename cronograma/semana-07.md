# Semana 07 — Computador, SO, Linux e JVM

**Período:** 03/02/2027 a 09/02/2027  
**Carga planejada:** 18h = 6 sessões de 3h; **1 dia livre**.  
**Pilares:** 6 (sistemas, SO, JVM), 10 (compilação, bytecode, JIT), 11 (Linux).  
**Observação:** as sessões **prioritárias** estão marcadas com ⭐.

> As convenções são as mesmas da [semana 1](semana-01.md#como-usar-esta-página). Os experimentos desta semana ficam em `exercicios/semana-07/`.

**Ambiente:** o macOS não tem `/proc` nem `free`, então use um container **Ubuntu com Docker** para os experimentos Linux e instale o JDK 21 dentro dele. No Windows, a alternativa é o [WSL2](https://learn.microsoft.com/windows/wsl/install).
```bash
docker run -it --name pdi-linux ubuntu:24.04 bash
# dentro do container:
apt update && apt install -y openjdk-21-jdk procps psmisc lsof less
```
Para abrir outro terminal no mesmo container, use `docker exec -it pdi-linux bash`.

**Livro base (gratuito):** [Operating Systems: Three Easy Pieces (OSTEP)](https://pages.cs.wisc.edu/~remzi/OSTEP/).

---

### Sessão 1 — Diagnóstico de CPU, memória e processos

**Tempo:** cerca de 40 min de diagnóstico, 60 min de estudo, 60 min de prática e 20 min de registro.

**Diagnóstico (sem IA)**
- Desenhe, como souber, o que acontece entre `java Main` e a primeira linha do `main` executar.
- Qual é a diferença entre um processo e uma thread?
- Onde ficam as variáveis locais e onde ficam os objetos em Java?
- Ordene pela velocidade de acesso: RAM, disco SSD, cache L1, registrador e rede.

**Estudar**
- O processo como abstração: espaço de endereçamento, estado e PID.
- As chamadas de sistema e a separação entre o modo usuário e o modo kernel.

**Ler**
- OSTEP, capítulos 4 (*The Abstraction: The Process*) e 5 (*Process API*).

**Praticar (Linux)**
1. Use `ps aux`, `top` (ou `htop`) e `pstree` para encontrar um processo `java` rodando.
2. **(autoral)** Rode um programa Java que fica em laço, encontre o PID e leia `/proc/<PID>/status`. Anote `VmRSS`, `Threads` e `State`.
3. Conte quantas threads uma JVM "vazia" (um `main` que só dorme) cria, e investigue quais são com `jcmd <PID> Thread.print`.

---

### Sessão 2 — CPU, cache e RAM; processos, threads e arquivos ⭐

**Tempo:** cerca de 50 min de estudo, 100 min de experimento e 30 min de explicação.

**Estudar**
- A hierarquia de memória e as ordens de grandeza de latência (os "*latency numbers every programmer should know*").
- A **localidade** espacial e temporal, e por que percorrer um array em sequência é rápido.
- A thread como uma unidade de execução que compartilha a memória do processo.
- Os **descritores de arquivo**: arquivos, sockets e *pipes* como "arquivos".

**Ler**
- OSTEP, capítulo 26 (*Concurrency: An Introduction*), só a parte sobre threads vs processos.
- [Javadoc — Thread](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Thread.html), o parágrafo inicial.

**Experimentos**
1. **(autoral)** Some uma matriz `int[4096][4096]` percorrendo **por linha** e **por coluna**. Meça os dois tempos (5 repetições, descartando as 2 primeiras) e explique a diferença usando o cache.
2. **(autoral)** Compare a soma de um `int[]` com a soma de uma `ArrayList<Integer>` de 10⁷ elementos. Explique a diferença com localidade e boxing.
3. Liste os descritores abertos por uma JVM: `ls -l /proc/<PID>/fd`. Abra um arquivo no seu programa e veja aparecer um novo descritor.

**Explicar sem consultar:** por que dois algoritmos O(n) podem ter tempos 10× diferentes.

---

### Sessão 3 — Memória virtual, stack e heap em Java ⭐

**Tempo:** cerca de 60 min de estudo, 90 min de experimento e 30 min de explicação.

**Estudar**
- A memória virtual: espaço de endereçamento, **páginas**, tradução de endereços e *page fault*, em nível conceitual.
- O mapa de memória de um processo JVM: heap, stacks das threads, *metaspace* e código.
- A **stack** guarda os frames de métodos, os primitivos locais e as referências; o **heap** guarda os objetos.
- `-Xss` (tamanho da stack), `-Xms`/`-Xmx` (heap), e a diferença entre `StackOverflowError` e `OutOfMemoryError`.

**Ler**
- OSTEP, capítulos 13 (*Address Spaces*) e 18 (*Paging: Introduction*).
- [JVM Specification — 2.5 Run-Time Data Areas](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-2.html#jvms-2.5)

**Experimentos**
1. **(autoral)** Provoque um `OutOfMemoryError: Java heap space` com `-Xmx64m`, adicionando objetos em uma lista. Repita com `-Xmx128m` e compare quantos objetos cabem.
2. Refaça o experimento de `StackOverflowError` da semana 4 e meça a profundidade com `-Xss256k` e com `-Xss2m`.
3. Rode `jcmd <PID> GC.heap_info` e `jcmd <PID> VM.flags` em um programa rodando e anote o tamanho padrão do heap da sua máquina.
4. Desenhe a stack e o heap para um trecho com 2 métodos, 3 variáveis locais e 2 objetos que se referenciam.

**Explicar sem consultar:** por que "objetos ficam no heap, mas a referência pode ficar na stack".

---

### Sessão 4 — javac, bytecode, class loading, JIT e GC em nível conceitual ⭐

**Tempo:** cerca de 60 min de estudo, 90 min de experimento e 30 min de explicação.

**Estudar**
- `javac` gera bytecode (`.class`), a JVM interpreta e o **JIT** (C1/C2) compila os trechos "quentes".
- Pilar 10: compilação vs interpretação vs JIT, e tipagem estática.
- O *class loading*: as fases de carga, ligação e **inicialização**, e quando um bloco `static` roda.
- O **garbage collector**: alcançabilidade a partir das *GC roots*, a hipótese geracional (young/old) e o G1 como padrão. As pausas existem.

**Ler**
- [JVM Specification — capítulo 5, Loading, Linking, and Initializing](https://docs.oracle.com/javase/specs/jvms/se21/html/jvms-5.html), a introdução e a seção 5.5.
- [Ferramenta javap](https://docs.oracle.com/en/java/javase/21/docs/specs/man/javap.html)
- [HotSpot GC Tuning Guide — Garbage Collector Implementation](https://docs.oracle.com/en/java/javase/21/gctuning/garbage-collector-implementation.html), só o conceito.

**Experimentos**
1. Rode `javap -c` em uma classe com um `for`, um `if` e uma concatenação de strings. Identifique as instruções de laço e de chamada (`invokevirtual`, `invokestatic`, `invokedynamic`).
2. **(autoral)** Crie classes com blocos `static` que imprimem uma mensagem e descubra **quando** cada uma é inicializada (no `new`, ao acessar uma constante, no `Class.forName`).
3. Rode um laço quente com `-XX:+PrintCompilation` e observe o método sendo compilado pelo JIT. Relacione isso com o *warm-up* da semana 2.
4. Rode um programa que cria muitos objetos temporários com `-Xlog:gc` e interprete 3 linhas do log.

**Explicar sem consultar:** desenhe o percurso **código Java → bytecode → JVM (interpretador/JIT) → SO → CPU**. É a evidência de nível 3 do pilar 6.

---

### Sessão 5 — Experimentos Linux: processos, memória e logs

**Tempo:** cerca de 30 min de estudo e 150 min de prática, incluindo o registro.

**Estudar**
- Os comandos `ps`, `top`, `kill` e os sinais (`SIGTERM` vs `SIGKILL`), além de `free -h`, `df -h`, `du -sh` e `lsof`.
- Permissões (`ls -l`, `chmod`, `chown`), redirecionamento (`>`, `2>&1`, `|`) e as variáveis de ambiente.
- Logs: `tail -f`, `grep`, `less`, e `journalctl` quando houver systemd.

**Ler**
- [The Linux Command Line (William Shotts), gratuito](https://linuxcommand.org/tlcl.php): os capítulos sobre permissões, processos e redirecionamento.

**Praticar**
1. **(autoral)** Rode uma aplicação Java (o estoque da semana 6 ou um `HttpServer` simples) em segundo plano, gravando logs em arquivo. Acompanhe com `tail -f` e filtre os erros com `grep`.
2. Envie `SIGTERM` e depois `SIGKILL`. Use um *shutdown hook* (`Runtime.addShutdownHook`) e veja qual sinal permite que ele rode.
3. Use `jstack <PID>` (ou `jcmd Thread.print`) com o programa travado em um `Thread.sleep` e identifique a thread `main` e o estado dela.
4. **(autoral)** Simule uma "falha de ambiente" (arquivo sem permissão de leitura ou variável de ambiente ausente), diagnostique a falha só pelos logs e registre os comandos usados.

**Explicar sem consultar:** a diferença entre `kill -15` e `kill -9` e o impacto em uma aplicação que grava dados.

---

### Sessão 6 — Revisão explicativa e síntese de execução

**Tempo:** cerca de 40 min de revisão ativa, 100 min de síntese e 40 min de registro.

**Revisão ativa:** sem consultar, explique processo, thread, memória virtual, stack, heap, bytecode, JIT e GC. Depois corrija com as notas.

**Síntese (o entregável):** escreva `exercicios/semana-07/fluxo-execucao.md` contendo:
- Um diagrama do percurso de `java Main` até a CPU, passando por class loading, interpretador e JIT, heap e stack, GC e as chamadas de sistema.
- Um experimento reproduzível (comandos e resultado) que demonstre **um** ponto do diagrama, como o JIT, o GC ou um OOM.
- Os limites do que você sabe: o que ficou só no nível conceitual.

**Registro:** atualize os níveis dos pilares 6, 10 e 11 em [`progresso.md`](../progresso.md).

---

## Entregável da semana
O fluxo de execução Java documentado, com um experimento simples.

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
