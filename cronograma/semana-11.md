# Semana 11 — Engenharia, testes, segurança e operação

**Período:** 27/01/2027 a 02/02/2027  
**Carga planejada:** 18h = 6 sessões de 3h; **1 dia livre**.  
**Pilares:** 8 (testes, depuração, design, refatoração), 12 (segurança), 11 (Docker, CI, logs).  
**Observação:** os pilares 8, 11 e 12 têm cobertura **seletiva e integrada**. Use a aplicação Spring da semana 10 como laboratório.

> As convenções são as mesmas da [semana 1](semana-01.md#como-usar-esta-página). Os arquivos desta semana ficam em `exercicios/semana-11/`.

---

### Sessão 1 — Diagnóstico de testes, debugging e autenticação

**Tempo:** cerca de 40 min de diagnóstico, 50 min de estudo, 70 min de prática e 20 min de registro.

**Diagnóstico (sem IA)**
- O que um teste unitário garante que um teste de integração não garante, e vice-versa?
- Quando você usaria um *mock*? Quando ele atrapalha?
- Qual é a diferença entre autenticação e autorização?
- Por que não se guarda uma senha com SHA-256 simples?
- Diante de um bug que "às vezes acontece", quais seriam os seus primeiros 3 passos?

**Estudar**
- A pirâmide (ou "troféu") de testes e seus limites.
- Um bom teste: nome descritivo, **Arrange-Act-Assert**, um comportamento por teste, determinismo e independência de ordem.

**Ler**
- [JUnit 5 User Guide](https://junit.org/junit5/docs/current/user-guide/): as seções "Parameterized Tests" e "Test Lifecycle".
- [Martin Fowler — The Practical Test Pyramid](https://martinfowler.com/articles/practical-test-pyramid.html)

**Praticar**
1. **(autoral)** Revise os testes das semanas 5, 6 e 10. Encontre um teste frágil ou que testa demais e reescreva-o.
2. **(autoral)** Converta 3 testes repetitivos em `@ParameterizedTest`.

---

### Sessão 2 — Testes unitários vs integração: o que cada um garante ⭐

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- O teste unitário puro (sem Spring) vs as fatias do Spring (`@WebMvcTest`, `@DataJpaTest`) vs o `@SpringBootTest`.
- O **Testcontainers**: testar contra um Postgres real em vez de H2, e por que o H2 pode esconder bugs (dialeto, locks, tipos).
- Mockito: `mock`, `when`, `verify`, e o risco de testar a implementação em vez do comportamento.
- A cobertura de código: o que ela mede e o que **não** mede.

**Ler**
- [Testcontainers for Java — Quickstart](https://java.testcontainers.org/quickstart/junit_5_quickstart/)
- [Spring Boot — Testing](https://docs.spring.io/spring-boot/reference/testing/index.html), a seção sobre os *test slices*.
- [Mockito — documentação](https://javadoc.io/doc/org.mockito/mockito-core/latest/org/mockito/Mockito.html), as seções 1 a 4.

**Praticar**
1. **(autoral)** Para "criar pedido" (semana 10), escreva: um teste unitário do service com o repositório falso, um `@DataJpaTest` com Testcontainers verificando a restrição `UNIQUE` da idempotência e um `@SpringBootTest` ponta a ponta.
2. **(autoral)** Escreva um teste de integração para o **N+1**, que falhe se o número de consultas passar de 2.
3. **Experimento:** encontre algo que passa no H2 e falha no Postgres (ou o contrário). Se não encontrar, registre o que pesquisou.
4. Rode a cobertura (JaCoCo ou a da IDE) e encontre uma linha "coberta" cujo comportamento **não** é verificado por nenhuma asserção.

**Explicar sem consultar:** qual teste você escreveria primeiro para uma regra de negócio nova, e por quê.

---

### Sessão 3 — Debugger, stack trace e investigação sistemática ⭐

**Tempo:** cerca de 40 min de estudo, 110 min de prática e 30 min de explicação.

**Estudar**
- O roteiro de [METODOLOGIA.md](../METODOLOGIA.md) ("Quando travar"): esperado vs ocorrido, reprodução mínima, hipótese e uma mudança por vez.
- Os recursos do debugger: *breakpoint* condicional, *exception breakpoint*, *evaluate expression*, *step into/over/out*, *watches* e *drop frame*.
- A leitura do stack trace: a exceção raiz, o `Caused by` e os frames do seu código vs os do framework.
- **`git bisect`** para achar o commit que introduziu um bug.
- A análise de causa raiz (**5 porquês**): a causa vs o sintoma.

**Ler**
- [IntelliJ IDEA — Debug code](https://www.jetbrains.com/help/idea/debugging-code.html) (ou o equivalente do VS Code).
- [Git — git-bisect](https://git-scm.com/docs/git-bisect)

**Praticar**
1. **(autoral)** Injete 3 bugs sutis na aplicação de estudo **em commits separados**: um *off-by-one*, um `equals` errado e uma transação mal posicionada. Faça 5 commits normais depois. Use o `git bisect` (com um teste como critério) para encontrar cada um.
2. **(autoral)** Use um *exception breakpoint* para parar no ponto exato de uma `NullPointerException` disparada dentro de um stream.
3. Pegue um bug real (seu, da faculdade ou de um projeto) e escreva uma **análise de causa raiz**: o sintoma, a reprodução, a hipótese, a evidência, a causa, a correção e o teste de regressão.

**Explicar sem consultar:** o caminho que você seguiu no exercício 3, do sintoma até a causa.

---

### Sessão 4 — Modularidade, SOLID (criticamente) e refatoração segura

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- **Coesão** e **acoplamento** como critérios centrais.
- SOLID **com senso crítico**: o problema que cada princípio resolve e quando aplicá-lo vira excesso de abstração.
- A refatoração como uma mudança de estrutura **sem** mudar o comportamento, protegida por testes. Os **testes de caracterização** servem para código sem testes.
- Os *code smells* comuns: método longo, classe "Deus", obsessão por primitivos e duplicação.
- A revisão de código: o que procurar e como comentar.

**Ler**
- [Refactoring Catalog (Martin Fowler)](https://refactoring.com/catalog/): *Extract Function*, *Replace Conditional with Polymorphism*, *Introduce Parameter Object* e *Replace Primitive with Object*.

**Praticar**
1. **(autoral)** Escolha um método longo, de um projeto seu ou de código da faculdade. Escreva **testes de caracterização** primeiro e refatore em passos pequenos, **um commit por passo**, com os testes passando a cada passo.
2. **(autoral)** Compare a versão com `if/else` em cadeia da semana 5 (descontos) com a versão polimórfica. Em que caso o `if/else` é melhor?
3. Faça uma **revisão de código** escrita do seu próprio PR da semana 10: 5 comentários, com pelo menos um sobre risco.

**Explicar sem consultar:** um exemplo em que aplicar um princípio SOLID piorou (ou pioraria) o código.

---

### Sessão 5 — Segurança: authn/authz, validação, segredos e OWASP ⭐

**Tempo:** cerca de 60 min de estudo, 90 min de prática e 30 min de explicação.

**Estudar**
- A tríade CIA (confidencialidade, integridade e disponibilidade).
- **Autenticação vs autorização.** A *Broken Access Control* é o 1º item do OWASP Top 10 (2021). O IDOR é um exemplo: acessar `/pedidos/42` de outro usuário.
- As **senhas**: hash lento com *salt* (bcrypt, scrypt ou Argon2), e por que não usar MD5 ou SHA simples.
- Sessão vs **JWT**: a finalidade, a assinatura (não é criptografia), a expiração, a revogação e onde guardar o token.
- A **injeção** (SQL injection): por que o `PreparedStatement` e os parâmetros resolvem (semana 10).
- XSS e CSRF em visão geral, e a validação de entrada no servidor.
- Os **segredos**: nada no repositório, use variáveis de ambiente ou um cofre, e saiba o que fazer se um segredo vazar.

**Ler**
- [OWASP Top 10 (2021)](https://owasp.org/Top10/): leia A01, A03 e A07.
- [OWASP Cheat Sheet — Password Storage](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)
- [OWASP Cheat Sheet — Authorization](https://cheatsheetseries.owasp.org/cheatsheets/Authorization_Cheat_Sheet.html)
- [OWASP Cheat Sheet — SQL Injection Prevention](https://cheatsheetseries.owasp.org/cheatsheets/SQL_Injection_Prevention_Cheat_Sheet.html)

**Praticar (apenas na sua aplicação local)**
1. **(autoral)** Escreva **de propósito** uma consulta por concatenação de strings na aplicação de estudo, demonstre a injeção com um teste e corrija com parâmetros. O teste passa a comprovar a correção.
2. **(autoral)** Adicione um "dono" aos pedidos e escreva um **teste de autorização**: o usuário A não pode ler o pedido de B (deve retornar 403 ou 404). Implemente com Spring Security básico ou com uma verificação no service.
3. **(autoral)** Grave as senhas com `BCryptPasswordEncoder` e explique o formato do hash gerado (custo, salt e hash).
4. Varra o seu repositório e os seus projetos atrás de segredos (`git log -p | grep -i password`, arquivos `.env`) e registre o que encontrou e o que corrigiu, **sem expor os valores**.

**Explicar sem consultar:** por que "o front não mostra o botão" não é autorização.

---

### Sessão 6 — Docker, CI e logs; revisão de decisão técnica

**Tempo:** cerca de 40 min de estudo, 100 min de prática e 40 min de registro.

**Estudar**
- Imagem vs container, camadas, `Dockerfile` *multi-stage* para Java e volumes.
- O Docker Compose: a aplicação + o Postgres, as variáveis de ambiente e o *healthcheck*.
- A CI: um pipeline que roda `mvn verify` (testes e Testcontainers) a cada *push*.
- Logs úteis (nível, contexto, sem dados sensíveis), métricas e *health* com o Spring Boot Actuator.

**Ler**
- [Docker — Get started](https://docs.docker.com/get-started/), as partes 1 a 3.
- [Docker — Multi-stage builds](https://docs.docker.com/build/building/multi-stage/)
- [GitHub Actions — documentação](https://docs.github.com/en/actions), a seção "Building and testing Java with Maven".
- [Spring Boot — Actuator Endpoints](https://docs.spring.io/spring-boot/reference/actuator/endpoints.html)

**Praticar**
1. **(autoral)** Escreva um `Dockerfile` *multi-stage* para a aplicação de estudo e compare o tamanho da imagem com e sem *multi-stage*.
2. **(autoral)** Faça um `docker-compose.yml` com a aplicação + o Postgres, com a senha vinda de uma variável de ambiente e **não commitada**.
3. **(autoral)** Crie o workflow do GitHub Actions rodando `mvn verify` e faça-o falhar de propósito com um teste quebrado.
4. **Experimento:** derrube o container do Postgres com a aplicação rodando. Leia os logs e o `/actuator/health` e registre o diagnóstico (a semana 7 já pediu algo parecido em Linux).

**Revisão de decisão técnica:** revise **uma** decisão registrada nas semanas anteriores. Ela ainda vale? O que mudou após a validação?

---

## Entregável da semana
Uma refatoração pequena com testes e uma nota de risco de segurança (injeção ou autorização), mais a aplicação rodando em Docker com CI.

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
