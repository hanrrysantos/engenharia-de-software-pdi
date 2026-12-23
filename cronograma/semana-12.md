# Semana 12 — Consolidação, auditoria e avaliação final

**Período:** 10/03/2027 a 16/03/2027  
**Carga planejada:** 18h = 6 sessões de 3h; **1 dia livre**.  
**Pilares:** todos, com ênfase em comprovar o nível 3 nos conteúdos selecionados.  
**Observação:** a meta é **comprovar o progresso**, não declarar domínio pleno de todos os pilares.

> As convenções são as mesmas da [semana 1](semana-01.md#como-usar-esta-página). Os arquivos desta semana ficam em `exercicios/semana-12/` e `diagnosticos/`.

**Regra da semana:** as sessões 2, 3 e 5 são **avaliação**. Não use IA em nenhum modo; a documentação oficial é permitida. Para garantir problemas inéditos, peça a outra pessoa que escolha os enunciados, ou sorteie-os antes da semana entre problemas que você **nunca abriu**.

---

### Sessão 1 — Selecionar lacunas críticas e revisar evidências

**Tempo:** cerca de 60 min de levantamento, 90 min de recuperação e 30 min de planejamento.

**Levantamento**
- Releia [`progresso.md`](../progresso.md), as avaliações quinzenais 1 a 5 e os campos "Lacunas" de todas as semanas.
- Monte uma tabela: o pilar, o nível declarado, **a evidência que o comprova** (link) e se a evidência é independente e inédita.
- Marque como "reavaliar" qualquer nível 3 que não tenha evidência independente (ver [AVALIACAO.md](../AVALIACAO.md)).

**Recuperação (escolha as 2 lacunas mais críticas dos pilares 1 a 6)**
- Para cada uma, faça uma variação **nova** de um exercício já feito e registre o resultado.

**Planejamento:** defina por escrito o que vai ser avaliado nas sessões 2, 3 e 5, para não decidir no dia.

---

### Sessão 2 — Desafio inédito de algoritmo sem IA

**Tempo:** cerca de 120 min de avaliação e 60 min de explicação e registro.

**Avaliação**
- **3 problemas inéditos** escolhidos por outra pessoa ou sorteados: 1 Easy de arrays/strings, 1 Easy ou Medium de estrutura (`Map`, `Set`, pilha ou fila) e 1 Medium de busca binária, two pointers, janela ou recursão.
- 40 min por problema. Escreva o README **antes** do código: entrada e saída, restrições, casos extremos e a abordagem em pseudocódigo.
- Para cada um: código, testes, complexidade de tempo e espaço com justificativa e uma abordagem alternativa descrita.

**Explicação (sem olhar o código):** escreva ou grave em áudio a explicação de por que cada solução funciona e qual entrada a quebraria.

**Registro:** use `diagnosticos/AAAA-MM-DD-final-algoritmos.md`. Inclua a comparação com as tentativas da sessão 1 da semana 1 e com a avaliação quinzenal 1.

---

### Sessão 3 — Java Core: pequena implementação independente e testada

**Tempo:** cerca de 140 min de implementação e 40 min de explicação e registro.

**Avaliação (sem Spring e sem consultar o código antigo).** Implemente um domínio **novo**, que não seja estoque nem pedidos. Sugestões: reserva de salas, biblioteca com empréstimos e multas, ou agenda de consultas. Requisitos:
- Ao menos uma classe com **invariante** protegido e uma exceção de domínio justificada (checked ou unchecked).
- `equals`/`hashCode` (ou record) coerentes com o uso em `Set`/`Map`.
- Uma interface com 2 implementações usadas por **composição**.
- Um `Comparator` composto, um stream com `groupingBy` e o `java.time` com `Clock` injetado nos testes.
- Uma operação que seja **segura para concorrência**, com a justificativa.
- Testes JUnit, incluindo os casos extremos.

**Explicação:** no README, uma decisão técnica com a alternativa rejeitada e o que você mudaria com mais tempo.

---

### Sessão 4 — Auditoria de projeto: explicar fluxo, riscos e trade-offs

**Tempo:** cerca de 130 min de auditoria e 50 min de redação.

Use [`modelos/auditoria-tecnica.md`](../modelos/auditoria-tecnica.md), e a IA só em modo mentor, registrado. É o **entregável 3** do [PDI](../PDI.md#entregáveis-ao-término).

**Auditoria:** escolha um fluxo **diferente** do auditado na semana 10 (no ReconPay, no e-commerce em microsserviços ou em outro projeto; ver [projetos/README.md](../projetos/README.md)) e cubra:
1. O fluxo completo: a entrada, a lógica, o IO (banco, fila, HTTP) e a saída, com o diagrama.
2. Os mecanismos: as transações, a concorrência, a idempotência e o tratamento de erros.
3. Os riscos: falhas parciais, N+1 ou consultas sem índice, autorização e segredos.
4. **Pelo menos um experimento** que confirme ou refute uma hipótese (teste, EXPLAIN, log ou reprodução de falha).
5. Os trade-offs: por que a solução provavelmente é assim e qual seria a alternativa.
6. O que você **não** consegue explicar ainda.

Separe o **observado** do **presumido** e nunca inclua segredos ou dados reais.

---

### Sessão 5 — Avaliação final: defesa técnica e investigação de falha

**Tempo:** cerca de 90 min de investigação e 90 min de defesa e registro.

**Parte A — Investigação de falha (90 min, sem IA)**
- Peça a alguém que introduza um bug na aplicação Spring da semana 10 ou 11 **sem contar onde**. Se não houver ninguém, use um commit de bug preparado na semana 11 cujo local você não lembre.
- Aplique o roteiro: o sintoma, a reprodução mínima, a hipótese, a evidência (debugger, logs, SQL ou `git bisect`), a causa raiz, a correção e o **teste de regressão**.

**Parte B — Defesa técnica (sem consulta)**
- Escolha a decisão técnica mais importante do ciclo (por exemplo, a fronteira transacional, a idempotência ou a estratégia de concorrência).
- Escreva a defesa em [`modelos/decisao-tecnica.md`](../modelos/decisao-tecnica.md): o contexto, as alternativas, as evidências, os trade-offs e quando revisitar.
- Se possível, **apresente em voz alta** para alguém (um colega, um mentor ou uma gravação) e responda a perguntas.

**Registro:** `diagnosticos/AAAA-MM-DD-avaliacao-final.md`, com o resultado das sessões 2, 3 e 5 na rubrica 0–4 de [AVALIACAO.md](../AVALIACAO.md).

---

### Sessão 6 — Retrospectiva: níveis 0–4, evidências e próximos 90 dias

**Tempo:** cerca de 90 min de retrospectiva e 90 min de planejamento do ciclo 2.

**Retrospectiva**
- Atualize **todo** o mapa de domínio em [`progresso.md`](../progresso.md): o nível inicial, o nível atual e o link da evidência de cada pilar.
- Preencha a seção "Retrospectiva final" de `progresso.md`: as horas totais reais, os níveis 3 e 4 comprovados, o que ainda não explica sem ajuda e a evidência mais importante de autonomia.
- Compare as horas planejadas por pilar ([MAPA-DE-PILARES.md](../MAPA-DE-PILARES.md)) com as realizadas.
- Responda: como mudou a sua forma de usar IA desde a semana 1?

**Backlog do ciclo 2 (próximos 90 dias)**
- As lacunas que ficaram em nível ≤2 nos pilares 1 a 6 (prioridade).
- Os tópicos de aprofundamento (A/X) que o diagnóstico mostrou valerem a pena, como árvores, grafos, programação dinâmica, Java Memory Model, mensageria real, system design e observabilidade.
- Um calendário inicial e uma meta verificável por mês.

---

## Entregável da semana
Um relatório final honesto (a avaliação final, a auditoria e a retrospectiva) e o backlog do segundo ciclo.

## Registro de execução
- **Horas previstas / realizadas:** 18h / __ h
- **Evidências (links):**
- **O que expliquei sem consultar:**
- **O que precisei pesquisar:**
- **Uso de IA (nenhum / mentor / acelerador):**
- **Lacunas e pré-requisitos:**
- **Revisões D+1 / D+3 / D+7 / D+14 agendadas:**
- **Nível de domínio antes → depois, com justificativa:**
