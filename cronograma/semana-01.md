# Semana 01 — Lógica aplicada, arrays e strings

**Período:** 23/12/2026 a 29/12/2026  
**Carga planejada:** 18h = 6 sessões de 3h; **1 dia livre**.  
**Pilares:** 1 (lógica), 2 (arrays/strings), 4 (resolução de problemas), 9 (lógica proposicional e aritmética).  
**Observação:** é a **semana do Natal**. Se precisar reduzir, priorize as sessões 1, 3 e 4 e registre as horas reais.

## Como usar esta página
- Cada sessão traz **o que estudar**, **onde ler**, **o que praticar** e **o que explicar sem consultar**. Não é preciso procurar material.
- Exercícios marcados como **(autoral)** são enunciados escritos aqui para você resolver; os demais estão no [LeetCode](https://leetcode.com/problemset/) (nível Easy). Para praticar em português, o [beecrowd](https://judge.beecrowd.com/) (categorias *Iniciante* e *Strings*) serve de alternativa.
- Não há gabaritos. A política de IA está em [METODOLOGIA.md](../METODOLOGIA.md): **nada de IA no diagnóstico nem na primeira tentativa**.
- Se não terminar a lista de exercícios, tudo bem: o que sobrar vai para a revisão da sessão 6 ou da semana 2. Fazer poucos exercícios bem feitos (README, testes, explicação) vale mais do que fazer muitos.
- Para cada exercício, crie `exercicios/semana-01/<nome>/` com o código, os testes e um `README.md` baseado em [`modelos/exercicio.md`](../modelos/exercicio.md).

### Pré-requisito técnico (uma vez, no início da sessão 1, em até 20 min)
- JDK 21 instalado (`java -version`).
- Um projeto Maven ou Gradle em `exercicios/` com **JUnit 5** ([guia do JUnit 5](https://junit.org/junit5/docs/current/user-guide/#writing-tests)).
- Uma IDE com debugger (IntelliJ ou VS Code). Você vai usar o debugger para rastrear laços.

---

### Sessão 1 — Diagnóstico de lógica: interpretação e rastreamento sem IA

**Tempo:** cerca de 45 min de diagnóstico, 50 min de estudo, 70 min de prática e 15 min de registro.

**1. Diagnóstico (sem IA nem consulta).** Crie `diagnosticos/AAAA-MM-DD-logica.md` a partir de [`modelos/diagnostico.md`](../modelos/diagnostico.md).
- Rastreie à mão o trecho abaixo e escreva o valor de `i`, `s` e `c` ao fim de cada iteração, depois a saída:
  ```java
  int s = 0, c = 0;
  for (int i = 1; i <= 10; i++) {
      if (i % 3 == 0 || i % 5 == 0) continue;
      s += i;
      if (s > 15) break;
      c++;
  }
  System.out.println(s + " " + c);
  ```
- Rastreie este outro trecho e diga quantas vezes `x` é impresso e por quê:
  ```java
  int x = 10;
  while (x > 0 && x % 4 != 0) {
      System.out.println(x);
      x -= 3;
  }
  ```
- Reescreva `!(a > 0 && b < 10)` sem o `!` externo.
- **(autoral)** Em linguagem natural, sem código: dado um array de inteiros, quantos números são pares **e** maiores que a média? Liste as entradas, as saídas e 3 casos extremos.
- Registre o nível inicial (0–4) e onde travou. Depois compare os rastreamentos com o **debugger** ou com o [Java Visualizer](https://pythontutor.com/java.html).

**2. Estudar**
- Operadores relacionais e lógicos (`&&`, `||`, `!`), **curto-circuito** e precedência.
- `if/else if/else`, `switch`, `for`, `while`, `do-while`, `break` e `continue`.
- Tabela de rastreamento de estado: uma coluna por variável e uma linha por iteração.
- Pilar 9: proposições, tabela-verdade, implicação e **Leis de De Morgan**.

**Ler**
- [Oracle Tutorial — Operators](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/operators.html)
- [Oracle Tutorial — Control Flow Statements](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/flow.html)
- Leis de De Morgan e tabela-verdade: qualquer material de Matemática Discreta (por exemplo, o capítulo 1 de *Rosen*, ou o material da sua faculdade).

**3. Praticar**
1. **(autoral)** Monte a tabela-verdade de `(p && !q) || (!p && q)` e diga qual operador conhecido ela representa. Confirme com um programa que imprime as 4 combinações.
2. **(autoral)** Conte, em um array, os elementos que atendem a duas condições independentes (por exemplo, divisível por 3 e negativo). Faça uma versão com `if` aninhado e outra com `&&`, e explique por que `else if` daria resultado errado para "contar os que atendem A e, separadamente, os que atendem B".
3. LeetCode 412 — *Fizz Buzz*. Depois mude a ordem dos `if` e explique o que quebra.

**4. Explicar sem consultar:** o que é curto-circuito, e um exemplo em que ele evita uma exceção (por exemplo, `i < arr.length && arr[i] > 0`).

---

### Sessão 2 — Decomposição de enunciados, testes de mesa e pseudocódigo curto

**Tempo:** cerca de 45 min de estudo, 100 min de prática e 35 min de explicação e registro.

**Estudar**
- O roteiro de decomposição: **entrada → saída → restrições → exemplos inventados → casos extremos → abordagem em pseudocódigo → código → testes**.
- Checklist de casos extremos: vazio, 1 elemento, todos iguais, negativos, zero, limites de `int` (`Integer.MAX_VALUE`) e entrada já ordenada ou invertida.
- Métodos estáticos pequenos: separar a lógica do `main` para conseguir testar.
- JUnit 5: `@Test`, `assertEquals`, `assertTrue` e `assertThrows`.
- Pilar 9: divisão inteira, `%` com números negativos em Java (`-7 % 3`), divisibilidade e overflow.

**Ler**
- [Oracle Tutorial — Primitive Data Types](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/datatypes.html), com atenção aos intervalos de `int` e `long`.
- [JLS §15.17.3 — Remainder Operator %](https://docs.oracle.com/javase/specs/jls/se21/html/jls-15.html#jls-15.17.3)
- [JUnit 5 — Writing Tests](https://junit.org/junit5/docs/current/user-guide/#writing-tests)

**Praticar.** Para cada problema, escreva o README **antes** de codar: entrada, saída, casos extremos e pseudocódigo.
1. **(autoral)** Soma dos dígitos de um inteiro, que pode ser negativo, **sem converter para String**.
2. **(autoral)** Verificar se um inteiro é palíndromo numérico (`12321`) sem String. O que acontece com `Integer.MAX_VALUE`?
3. **(autoral)** Ano bissexto: escreva a regra como proposição lógica antes do código e teste 1900, 2000, 2024 e 2023.
4. **Experimento:** imprima `Integer.MAX_VALUE + 1`, `-7 % 3` e `-7 / 2`. Explique cada resultado com a JLS.

**Explicar sem consultar:** faça o teste de mesa completo do exercício 1 com a entrada `-905`.

---

### Sessão 3 — Arrays: percorrer, contar e buscar; casos extremos

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação e registro.

**Estudar**
- Declaração e inicialização, índices de `0` a `length-1`, valores padrão e `ArrayIndexOutOfBoundsException`.
- **Arrays são referências:** o que acontece quando você passa um array para um método e o altera lá dentro, e a diferença entre `==` e `Arrays.equals`.
- `for` com índice vs `for-each`: quando o `for-each` não serve (quando você precisa do índice ou de comparar vizinhos).
- Padrões de varredura: **acumulador**, **contador**, **máximo/mínimo** (inicializar com o primeiro elemento vs `Integer.MIN_VALUE`), **busca linear** (primeiro e último índice) e **flag**.
- A classe utilitária `Arrays`: `toString`, `fill`, `copyOf`, `copyOfRange`, `equals` e `sort` (só para usar, não para estudar o algoritmo).
- Introdução a matrizes `int[][]`: linhas, colunas e percorrer por linha vs por coluna.

**Ler**
- [Oracle Tutorial — Arrays](https://docs.oracle.com/javase/tutorial/java/nutsandbolts/arrays.html)
- [JLS cap. 10 — Arrays](https://docs.oracle.com/javase/specs/jls/se21/html/jls-10.html) (seções 10.1 a 10.4 e 10.7)
- [Javadoc — java.util.Arrays](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/util/Arrays.html)

**Praticar**
1. **(autoral)** Primeiro índice de um valor, retornando `-1` se não existir. Teste com array vazio, valor ausente, valor repetido e valor na última posição. Depois faça a versão "último índice".
2. **(autoral)** Maior e **segundo maior** valor distintos em uma única passada. E se todos forem iguais? E se houver um só elemento?
3. LeetCode 485 — *Max Consecutive Ones*.
4. LeetCode 66 — *Plus One*. Qual é o caso extremo que obriga a criar um array novo?
5. **(autoral)** Some cada linha e cada coluna de uma matriz `int[][]` e retorne o índice da linha de maior soma.
6. **Experimento:** escreva um método `void zerar(int[] a)` e outro `void reatribuir(int[] a)` que faz `a = new int[3]`. Chame os dois e explique por que só um altera o array original.

**Explicar sem consultar:** por que inicializar o máximo com `0` é um bug, e um caso de teste que o revela.

---

### Sessão 4 — Strings: índices, frequência e comparação

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação e registro.

**Estudar**
- **Imutabilidade** de `String` e o que isso significa para métodos como `toUpperCase()`.
- `length()`, `charAt`, `substring(início, fim)` (com **fim exclusivo**), `indexOf`, `contains`, `split`, `trim`/`strip` e `toCharArray`.
- `equals` vs `==`, `equalsIgnoreCase` e `compareTo` (ordem lexicográfica).
- `char` como número: `c - 'a'`, `(char) ('a' + 2)` e `Character.isLetter/isDigit/toLowerCase`.
- **Vetor de frequência** `int[26]` para letras minúsculas: a ideia central da semana.
- `StringBuilder`: por que concatenar com `+` dentro de um laço é caro.

**Ler**
- [Oracle Tutorial — Strings](https://docs.oracle.com/javase/tutorial/java/data/strings.html), incluindo as subpáginas sobre comparação e `StringBuilder`.
- [Javadoc — String](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/String.html)
- [Javadoc — Character](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Character.html)
- [Javadoc — StringBuilder](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/StringBuilder.html)

**Praticar**
1. **(autoral)** Conte vogais e consoantes ignorando espaços, dígitos e maiúsculas/minúsculas.
2. LeetCode 125 — *Valid Palindrome*: primeiro com uma String auxiliar, depois sem ela.
3. LeetCode 242 — *Valid Anagram*: primeiro com laços aninhados (força bruta), depois com `int[26]`. Compare as duas versões.
4. LeetCode 387 — *First Unique Character in a String*.
5. LeetCode 14 — *Longest Common Prefix*.
6. **Experimento:** compare `new String("a") == "a"` com `"a" == "a"` e com `equals`. Depois meça com `System.nanoTime()` a concatenação de 100 mil caracteres usando `+` e usando `StringBuilder`. Registre os números e uma hipótese para a diferença.

**Explicar sem consultar:** como o vetor `int[26]` transforma "contar letras" em acesso direto por índice, e para quais entradas ele **não** funciona (acentos, maiúsculas, Unicode).

---

### Sessão 5 — Problemas inéditos fáceis com justificativa

**Formato cronometrado:** **25 min por problema, sem IA**. Se o tempo estourar, registre onde parou e passe para o próximo. Para cada problema, escreva primeiro a **força bruta** e só depois tente melhorar.

**Estudar (30 min)**
- **Two pointers**: um índice em cada ponta, ou um ponteiro de leitura e outro de escrita.
- **Frequência com array** vs **laços aninhados**: compare de forma intuitiva quantas operações cada um faz para n = 10, 1.000 e 100.000. Big O formal é tema da semana 2.
- Pilar 9: a soma `1 + 2 + … + n = n(n+1)/2`, e por que ela pode estourar `int`.

**Praticar (escolha 4 ou 5)**
1. LeetCode 217 — *Contains Duplicate*: força bruta, depois ordenando. A versão com `Set` fica para a semana 3.
2. LeetCode 268 — *Missing Number*: resolva com a fórmula de somatório e justifique a correção.
3. LeetCode 344 — *Reverse String* (two pointers).
4. LeetCode 283 — *Move Zeroes* (ponteiro de leitura e ponteiro de escrita).
5. LeetCode 26 — *Remove Duplicates from Sorted Array*.
6. LeetCode 121 — *Best Time to Buy and Sell Stock*: força bruta e depois uma passada.

**Justificativa obrigatória no README de cada problema:** por que funciona, qual caso extremo você testou e o que mudaria se o array **não** estivesse ordenado (quando o problema fala em ordenação).

---

### Sessão 6 — Revisão independente e registro de lacunas

**Tempo:** cerca de 60 min de revisão ativa, 70 min de problemas inéditos e 50 min de registro.

**Revisão ativa (sem olhar o código antigo)**
- Refaça de cabeça 2 problemas da semana com **entrada alterada**. Por exemplo: o *Valid Anagram* aceitando maiúsculas, ou o primeiro índice retornando **todos** os índices.
- Explique em voz alta, ou por escrito em 5 linhas, cada padrão de varredura: acumulador, contador, máximo, busca linear, frequência e two pointers.
- Repita o rastreamento do diagnóstico da sessão 1 e compare com o que você respondeu antes.

**Problemas inéditos (sem IA)**
1. LeetCode 392 — *Is Subsequence*.
2. LeetCode 383 — *Ransom Note*.
3. **(autoral)** Dado um array de inteiros, encontre o comprimento da maior sequência **estritamente crescente contígua**. Defina você mesmo os casos extremos.

**Registro**
- Preencha o diagnóstico final (nível antes → depois) em `diagnosticos/`.
- Crie em `revisoes/` os arquivos de revisão para os tópicos mais frágeis, com datas D+1, D+3, D+7 e D+14.
- Preencha o "Registro de execução" abaixo e a linha da semana em [`progresso.md`](../progresso.md).

---

## Entregável da semana
Explicar algoritmos de varredura e apresentar soluções Java com casos de borda: pelo menos **6 exercícios** em `exercicios/semana-01/`, cada um com testes JUnit e README.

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
