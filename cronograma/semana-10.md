# Semana 10 — Spring, JPA e comunicação entre serviços

**Período:** 24/02/2027 a 02/03/2027  
**Carga planejada:** 18h = 6 sessões de 3h; **1 dia livre**.  
**Pilares:** 7 (Spring, JPA, idempotência, mensageria), 8 (fronteiras e falhas), 5 (proxies e anotações).  
**Observação:** uma tecnologia estar presente no projeto não significa que você a domina. O objetivo é **explicar o que o framework faz por você**.

> As convenções são as mesmas da [semana 1](semana-01.md#como-usar-esta-página). Os arquivos desta semana ficam em `exercicios/semana-10/`.

**Projeto de estudo:** gere uma aplicação em [start.spring.io](https://start.spring.io/) com Java 21, Maven e as dependências Spring Web, Spring Data JPA, PostgreSQL Driver e Validation. Use o Postgres da semana 9 e porte para ela o domínio de estoque/pedidos das semanas 5, 6 e 9.

---

### Sessão 1 — Diagnóstico de Spring DI, persistência e APIs

**Tempo:** cerca de 40 min de diagnóstico, 40 min de estudo, 80 min de prática e 20 min de registro.

**Diagnóstico (sem IA)**
- O que é injeção de dependência? Por que não usar `new` direto no controller?
- O que acontece quando chega um `GET /produtos/1` em uma aplicação Spring Boot? Liste as etapas que conhece.
- O que o `@Transactional` faz? O que acontece se um método `@Transactional` chama outro da mesma classe?
- O que é o problema N+1?

**Estudar**
- O que o Spring Boot faz: autoconfiguração, servidor embutido e *starters*.
- A estrutura em camadas: controller → service → repository.

**Ler**
- [Spring Guide — Building a RESTful Web Service](https://spring.io/guides/gs/rest-service/)
- [Spring Boot Reference — Developing with Spring Boot / Auto-configuration](https://docs.spring.io/spring-boot/reference/using/auto-configuration.html)

**Praticar**
1. Suba o projeto e crie `GET /produtos` com dados em memória.
2. Rode com `--debug` e leia o relatório de autoconfiguração (*conditions evaluation report*). Anote 3 configurações que o Boot fez sozinho.

---

### Sessão 2 — Ciclo de requisição e IoC/DI ⭐

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- O contêiner IoC: *beans*, `ApplicationContext`, *component scan*, `@Component`/`@Service`/`@Repository` e `@Configuration` + `@Bean`.
- A **injeção por construtor** (preferível) vs por campo, e por que a primeira facilita os testes.
- Os escopos (singleton por padrão) e o que isso significa para o **estado mutável em beans** (lembre a semana 8).
- O ciclo da requisição: a thread do Tomcat, os filtros, o `DispatcherServlet`, o *handler mapping*, o controller, o Jackson (serialização) e a resposta.
- A validação com `@Valid` e o tratamento global de erros (`@RestControllerAdvice`).

**Ler**
- [Spring Framework — The IoC Container](https://docs.spring.io/spring-framework/reference/core/beans.html), as seções "Introduction", "Overview" e "Dependencies".
- [Spring Framework — DispatcherServlet](https://docs.spring.io/spring-framework/reference/web/webmvc/mvc-servlet.html)

**Praticar**
1. **(autoral)** Implemente o CRUD de produtos com controller, service e repository em memória (a interface da semana 5), com injeção por construtor e validação dos campos.
2. **(autoral)** Crie um `@RestControllerAdvice` que transforma as exceções de domínio em 404, 409 e 400, com um corpo de erro padronizado.
3. **Experimento:** coloque um contador `int` como campo de um `@Service` e faça 1.000 requisições concorrentes (por exemplo, com `ab`, `hey` ou um cliente Java com pool). O valor final está certo? Por quê?
4. **(autoral)** Teste o service **sem Spring** (um `new` com o repositório falso) e o controller com `@WebMvcTest`.

**Explicar sem consultar:** desenhe o caminho de `POST /produtos`, da *socket* ao `INSERT`.

---

### Sessão 3 — JDBC, JPA e N+1 com teste ou log de SQL ⭐

**Tempo:** cerca de 50 min de estudo, 100 min de experimento e 30 min de explicação.

**Estudar**
- JDBC puro: `Connection`, `PreparedStatement` (e por que ele previne SQL injection), `ResultSet` e o *pool* de conexões (HikariCP).
- JPA/Hibernate: `@Entity`, `@Id`, relacionamentos (`@ManyToOne`, `@OneToMany`), o **contexto de persistência** e o *dirty checking*.
- `FetchType.LAZY` vs `EAGER`, e a `LazyInitializationException`.
- O **N+1**: o que é, como detectar (pelo log de SQL) e como corrigir (`JOIN FETCH`, `@EntityGraph`, projeções/DTOs).
- O que o Spring Data gera a partir do nome do método.

**Ler**
- [Spring Data JPA — Reference](https://docs.spring.io/spring-data/jpa/reference/), as seções "JPA Query Methods" e "Fetch and LoadGraphs" (*Entity Graph*).
- [Hibernate ORM User Guide — Fetching](https://docs.jboss.org/hibernate/orm/current/userguide/html_single/Hibernate_User_Guide.html#fetching)

**Experimentos**
1. **(autoral)** Implemente "listar pedidos de um cliente" **com JDBC puro** (`JdbcTemplate` ou `PreparedStatement`) e depois com JPA. Compare a quantidade de código e o SQL gerado.
2. **(autoral)** Com `Pedido` → `@OneToMany` `itens`, liste 50 pedidos e acesse os itens. Com `logging.level.org.hibernate.SQL=DEBUG`, **conte as consultas** (devem ser 51).
3. Corrija com `JOIN FETCH` ou `@EntityGraph` e conte de novo. Escreva um teste que **falha** se o número de consultas voltar a crescer (por exemplo, com `Statistics` do Hibernate).
4. **Experimento:** provoque uma `LazyInitializationException` acessando uma coleção *lazy* fora da transação, e explique o motivo.

**Explicar sem consultar:** por que o N+1 não aparece em teste com 3 registros e derruba a produção com 10 mil.

---

### Sessão 4 — Transações, fronteiras e tratamento de falhas ⭐

**Tempo:** cerca de 50 min de estudo, 100 min de experimento e 30 min de explicação.

**Estudar**
- O `@Transactional` é implementado por **proxy**: a chamada interna (*self-invocation*) não passa pelo proxy.
- As regras de rollback: por padrão, `RuntimeException` faz rollback e uma exceção **checked**, não (relacione com a semana 5).
- A propagação `REQUIRED` vs `REQUIRES_NEW`, e o `readOnly`.
- **Onde** colocar a fronteira transacional (no service, não no controller) e o que **não** fazer dentro dela (chamadas HTTP lentas).
- O lock otimista com `@Version` (o mesmo conceito da semana 9).

**Ler**
- [Spring Framework — Declarative Transaction Management](https://docs.spring.io/spring-framework/reference/data-access/transaction/declarative.html), incluindo "Understanding the Spring Framework's Declarative Transaction Implementation" e "Rolling Back a Declarative Transaction".
- [Jakarta Persistence — @Version (Javadoc)](https://jakarta.ee/specifications/persistence/3.1/apidocs/jakarta.persistence/jakarta/persistence/version)

**Experimentos**
1. **(autoral)** No service, "criar pedido" baixa o estoque e grava o pedido. Force uma exceção depois da baixa e verifique o rollback. Repita com uma exceção **checked** e explique a diferença.
2. **Experimento:** chame um método `@Transactional` a partir de outro método da mesma classe, sem transação, e mostre que o rollback não ocorre. Corrija.
3. **(autoral)** Adicione `@Version` ao `Produto`, simule duas atualizações concorrentes e trate a `OptimisticLockingFailureException` com uma resposta 409.
4. **(autoral)** Registre uma decisão técnica: onde ficou a fronteira transacional de "criar pedido" e por quê.

**Explicar sem consultar:** por que o `@Transactional` em um método `private` ou em uma chamada interna não funciona.

---

### Sessão 5 — Idempotência, retries e mensageria introdutória

**Tempo:** cerca de 60 min de estudo, 90 min de prática e 30 min de explicação.

**Estudar**
- As **falhas parciais**: o cliente não sabe se o servidor processou (timeout depois do commit).
- A **idempotência**: os métodos idempotentes, a `Idempotency-Key` em POSTs e a deduplicação com uma restrição `UNIQUE`.
- Os **retries** com *backoff* exponencial e *jitter*, os timeouts e por que repetir sem idempotência duplica efeitos.
- A comunicação **síncrona** (HTTP) vs **assíncrona** (fila), e quando usar cada uma.
- A mensageria em visão geral: produtor, fila/tópico, consumidor, *ack*, entrega **at-least-once** e a necessidade de consumidores idempotentes.
- O padrão **Transactional Outbox**: gravar o evento na mesma transação.

**Ler**
- [Stripe — Idempotent requests](https://docs.stripe.com/api/idempotent_requests)
- [Azure Architecture — Retry pattern](https://learn.microsoft.com/azure/architecture/patterns/retry)
- [microservices.io — Transactional outbox](https://microservices.io/patterns/data/transactional-outbox.html)

**Praticar**
1. **(autoral)** Implemente a `Idempotency-Key` no `POST /pedidos`: a mesma chave devolve o mesmo pedido sem criar outro. Garanta isso no banco com `UNIQUE`, e não só em memória. Teste com duas requisições concorrentes com a mesma chave.
2. **(autoral)** Escreva um cliente que chama um serviço "instável" (que falha 50% das vezes) com retry, backoff e timeout. Registre as tentativas no log.
3. **(autoral)** Simule uma fila com uma tabela `outbox` e um *job* agendado (`@Scheduled`) que "publica" os eventos. O que acontece se o job cair depois de publicar e antes de marcar o evento como enviado?
4. **Opcional:** suba um RabbitMQ com Docker e troque a simulação por uma fila real.

**Explicar sem consultar:** por que *at-least-once* + consumidor idempotente funciona como "exatamente uma vez" na prática.

---

### Sessão 6 — Avaliação quinzenal 5: auditoria guiada do ReconPay

**Tempo:** cerca de 120 min de auditoria e 60 min de explicação e registro.

Copie [`modelos/auditoria-tecnica.md`](../modelos/auditoria-tecnica.md) e [`modelos/avaliacao-quinzenal.md`](../modelos/avaliacao-quinzenal.md). Sem IA para as conclusões.

**Auditoria:** no **ReconPay** (ou em outro projeto Java com Spring; ver [projetos/README.md](../projetos/README.md)), escolha **uma rota** e registre **apenas fatos observáveis** (código, logs, SQL e testes):
1. O fluxo: o controller, o service, a fronteira transacional, as consultas (procure N+1 no log de SQL) e a resposta.
2. As falhas: o que acontece se o banco cair no meio? E se a mesma requisição chegar duas vezes?
3. A concorrência: há estado mutável em beans? Há risco de lost update?
4. Um **experimento** que valide uma das suas afirmações (um teste, um log ou um EXPLAIN).
5. O que você **não** consegue explicar ainda.

Separe com clareza o "comportamento observado" da "intenção presumida".

**Registro:** atualize os níveis do pilar 7 e as observações do pilar 8 em [`progresso.md`](../progresso.md).

---

## Entregável da semana
A auditoria de uma rota do ReconPay com fatos observáveis, mais a aplicação de estudo com o N+1 corrigido e a idempotência.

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
