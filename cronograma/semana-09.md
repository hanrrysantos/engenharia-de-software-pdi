# Semana 09 — Redes, SQL e transações

**Período:** 13/01/2027 a 19/01/2027  
**Carga planejada:** 18h = 6 sessões de 3h; **1 dia livre**.  
**Pilares:** 7 (redes, HTTP, SQL, transações), 6 (sockets e concorrência no banco), 12 (HTTPS, em nível de visão geral).  
**Observação:** use um banco local de demonstração, **sem dados pessoais**.

> As convenções são as mesmas da [semana 1](semana-01.md#como-usar-esta-página). Os arquivos desta semana ficam em `exercicios/semana-09/`.

**Ambiente:** suba um PostgreSQL local com Docker, ou com o PostgreSQL instalado no WSL:
```bash
docker run --name pdi-pg -e POSTGRES_PASSWORD=pdi -p 5432:5432 -d postgres:16
docker exec -it pdi-pg psql -U postgres
```

---

### Sessão 1 — Diagnóstico de HTTP, DNS, SQL e ACID

**Tempo:** cerca de 45 min de diagnóstico, 45 min de estudo, 70 min de prática e 20 min de registro.

**Diagnóstico (sem IA)**
- Descreva o que acontece entre digitar uma URL no navegador e a página aparecer.
- Qual é a diferença entre GET, POST, PUT, PATCH e DELETE? Quais são idempotentes?
- O que significam os códigos 200, 201, 204, 301, 400, 401, 403, 404, 409, 500 e 503?
- Escreva de memória um `SELECT` com `JOIN`, `GROUP BY` e `HAVING`.
- O que significa cada letra de ACID?

**Estudar**
- As camadas em visão geral: aplicação (HTTP), transporte (TCP), rede (IP) e enlace.
- O DNS: o nome vira um IP, com cache e TTL.

**Ler**
- [MDN — An overview of HTTP](https://developer.mozilla.org/en-US/docs/Web/HTTP/Overview)
- [MDN — How does the Internet work?](https://developer.mozilla.org/en-US/docs/Learn/Common_questions/Web_mechanics/How_does_the_Internet_work)

**Praticar**
1. `nslookup` ou `dig` de 3 domínios. Anote os IPs, o TTL e os servidores de nome.
2. `curl -v https://example.com`: identifique a resolução, a conexão TCP, o *handshake* TLS, a requisição, os cabeçalhos e a resposta.

---

### Sessão 2 — Requisição HTTP: cliente, rede e servidor ⭐

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- O TCP: o *handshake* de 3 vias, a conexão confiável e ordenada, e as portas.
- O HTTPS e o TLS em visão geral: certificado, confidencialidade e integridade (pilar 12).
- As mensagens HTTP: linha inicial, cabeçalhos (`Content-Type`, `Accept`, `Authorization`, `Cache-Control`) e corpo.
- Os métodos **seguros** e **idempotentes**, e por que isso importa para os *retries* (semana 10).
- O servidor: socket aceito, thread ou *worker*, roteamento e resposta (relacione com a semana 8).

**Ler**
- [MDN — HTTP Messages](https://developer.mozilla.org/en-US/docs/Web/HTTP/Messages)
- [MDN — HTTP request methods](https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods), incluindo as definições de *safe* e *idempotent*.
- [Javadoc — java.net.http.HttpClient](https://docs.oracle.com/en/java/javase/21/docs/api/java.net.http/java/net/http/HttpClient.html)

**Praticar**
1. **(autoral)** Escreva um servidor HTTP mínimo **sem framework** com `com.sun.net.httpserver.HttpServer`, com `GET /produtos` (JSON escrito à mão) e `POST /produtos`. Responda com os códigos corretos.
2. **(autoral)** Escreva um cliente com `HttpClient` que chama o servidor. Teste os erros 404, 400 e um *timeout*.
3. Use o `curl -v` contra o seu servidor e o DevTools (aba Network) contra um site real, e compare os cabeçalhos.
4. **Experimento:** use um *executor* com 1 thread no servidor e um `sleep` no *handler*, e faça 5 requisições simultâneas. Depois troque para um pool. Relacione o resultado com a semana 8.

**Explicar sem consultar:** desenhe a requisição do exercício 2, do `HttpClient.send` até o *handler* e de volta.

---

### Sessão 3 — SQL: joins, filtros, chaves e normalização

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- O modelo relacional: tabelas, **chave primária**, **chave estrangeira** e restrições (`NOT NULL`, `UNIQUE`, `CHECK`).
- `INNER JOIN` vs `LEFT JOIN`, e o que acontece com as linhas sem correspondência.
- `WHERE` vs `HAVING`, `GROUP BY`, as funções de agregação, `ORDER BY` e `LIMIT`.
- Subconsultas e `EXISTS`.
- **Normalização** (1FN, 2FN e 3FN) em termos práticos, e quando desnormalizar.

**Ler**
- [PostgreSQL Tutorial — The SQL Language](https://www.postgresql.org/docs/current/tutorial-sql.html), incluindo "Joins Between Tables" e "Aggregate Functions".
- [PostgreSQL — Constraints](https://www.postgresql.org/docs/current/ddl-constraints.html)

**Praticar**
1. **(autoral)** Modele `clientes`, `produtos`, `pedidos` e `itens_pedido` com as PKs, FKs e restrições. Popule com dados fictícios usando `generate_series`.
2. **(autoral)** Escreva consultas para: o total gasto por cliente, os clientes **sem** pedidos, os 5 produtos mais vendidos, os pedidos acima da média e o faturamento mensal.
3. LeetCode SQL 175 (*Combine Two Tables*), 181 (*Employees Earning More Than Their Managers*) e 183 (*Customers Who Never Order*).
4. **(autoral)** Pegue uma tabela desnormalizada (por exemplo, uma planilha de pedidos com o nome e o e-mail do cliente repetidos) e normalize até a 3FN, justificando cada passo.

**Explicar sem consultar:** a diferença de resultado entre `INNER JOIN` e `LEFT JOIN` para "clientes e seus pedidos".

---

### Sessão 4 — Índices e EXPLAIN/planos de consulta ⭐

**Tempo:** cerca de 50 min de estudo, 100 min de experimento e 30 min de explicação.

**Estudar**
- O índice **B-tree**: o que é, por que a busca fica O(log n) (conecte com a busca binária) e o custo na escrita.
- `EXPLAIN` vs `EXPLAIN ANALYZE`, e os planos *Seq Scan*, *Index Scan*, *Index Only Scan* e *Bitmap Scan*.
- Os **índices compostos** e a ordem das colunas.
- Quando o índice não é usado: função na coluna, `LIKE '%x'`, baixa seletividade e tipos diferentes.

**Ler**
- [PostgreSQL — Indexes](https://www.postgresql.org/docs/current/indexes.html), os capítulos 11.1 a 11.3 e 11.5.
- [PostgreSQL — Using EXPLAIN](https://www.postgresql.org/docs/current/using-explain.html)
- [Use The Index, Luke](https://use-the-index-luke.com/), o capítulo "Anatomy of an Index".

**Experimentos**
1. **(autoral)** Crie a tabela `pedidos` com cerca de 1 milhão de linhas. Rode `EXPLAIN ANALYZE` de uma busca por `cliente_id` **sem** índice, crie o índice e repita. Registre os planos e os tempos.
2. **(autoral)** Crie um índice composto `(cliente_id, data)` e teste consultas que filtram só por `cliente_id`, só por `data` e pelos dois. Qual usa o índice?
3. **Experimento:** `WHERE lower(email) = ...` com índice em `email`. Ele usa o índice? Corrija com um índice de expressão.
4. **Experimento:** meça o tempo de 100 mil `INSERT`s com 0, 1 e 3 índices.

**Explicar sem consultar:** por que adicionar índice em todas as colunas é uma má ideia.

---

### Sessão 5 — Transações, isolamento e concorrência no banco ⭐

**Tempo:** cerca de 50 min de estudo, 100 min de experimento e 30 min de explicação.

**Estudar**
- `BEGIN`, `COMMIT` e `ROLLBACK`, e o que cada letra de ACID garante na prática.
- As anomalias: *dirty read*, *non-repeatable read*, *phantom read* e **lost update**.
- Os níveis de isolamento. O padrão do PostgreSQL é **Read Committed**, e o que *Repeatable Read* e *Serializable* acrescentam.
- O lock pessimista (`SELECT ... FOR UPDATE`) vs o otimista (coluna `versao`).
- Relacione com a semana 8: é o mesmo problema de *check-then-act*, agora no banco.

**Ler**
- [PostgreSQL — Transactions (tutorial)](https://www.postgresql.org/docs/current/tutorial-transactions.html)
- [PostgreSQL — Transaction Isolation](https://www.postgresql.org/docs/current/transaction-iso.html)
- [PostgreSQL — Explicit Locking, Row-Level Locks](https://www.postgresql.org/docs/current/explicit-locking.html#LOCKING-ROWS)

**Experimentos (abra 2 sessões `psql` lado a lado)**
1. **(autoral)** Reproduza um **lost update**: as duas sessões leem o saldo, calculam e gravam. Registre a sequência de comandos e o resultado.
2. Corrija com `SELECT ... FOR UPDATE` e observe a segunda sessão **bloqueando**.
3. Corrija de outra forma, com uma coluna `versao` (`UPDATE ... WHERE versao = ?`), e verifique as linhas afetadas.
4. Repita o experimento 1 com `SET TRANSACTION ISOLATION LEVEL REPEATABLE READ` e leia o erro que o PostgreSQL devolve.
5. **(autoral)** Uma transferência entre duas contas, em que a segunda operação falha: mostre que o `ROLLBACK` preserva a consistência.

**Explicar sem consultar:** a diferença entre lock pessimista e controle otimista, e quando cada um é preferível.

---

### Sessão 6 — Revisão com rastreamento de requisição real

**Tempo:** cerca de 30 min de revisão ativa, 110 min de rastreamento e 40 min de registro.

**Revisão ativa:** sem consultar, explique DNS → TCP → TLS → HTTP, os joins, o B-tree, o EXPLAIN e o lost update.

**Rastreamento:** em um projeto seu (ReconPay ou outro, ver [projetos/README.md](../projetos/README.md)) ou no servidor da sessão 2 ligado ao Postgres:
1. Escolha **uma rota** que lê e grava no banco.
2. Rastreie: a requisição (com `curl -v`), o *handler* ou controller, o SQL executado (habilite o log de SQL), a transação e a resposta.
3. Desenhe o **diagrama de sequência** (cliente → rede → servidor → banco → resposta).
4. Rode `EXPLAIN ANALYZE` na consulta principal e escreva uma nota: ela usa índice? Há risco de lost update?

**Registro:** atualize os níveis do pilar 7 em [`progresso.md`](../progresso.md).

---

## Entregável da semana
O diagrama da requisição e uma nota sobre a consulta e a transação.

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
