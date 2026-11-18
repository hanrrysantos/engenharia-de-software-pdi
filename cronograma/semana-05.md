# Semana 05 — Java Core: objetos e contratos

**Período:** 16/12/2026 a 22/12/2026  
**Carga planejada:** 18h = 6 sessões de 3h; **1 dia livre**.  
**Pilares:** 5 (Java Core e OO), 10 (passagem de parâmetros e tipagem), 8 (design e testes).

> As convenções são as mesmas da [semana 1](semana-01.md#como-usar-esta-página). Os exercícios desta semana ficam em `exercicios/semana-05/`.

**Livro de apoio (opcional, recomendado):** *Effective Java*, 3ª ed., de Joshua Bloch. Os itens citados abaixo pertencem a ele.

---

### Sessão 1 — Diagnóstico Java sem Spring: tipos e referências

**Tempo:** cerca de 40 min de diagnóstico, 50 min de estudo, 70 min de experimentos e 20 min de registro.

**Diagnóstico (sem IA)**
- Java é "passagem por valor" ou "por referência"? Justifique com um exemplo.
- O que imprime o código abaixo, e por quê?
  ```java
  Integer a = 127, b = 127, c = 128, d = 128;
  System.out.println((a == b) + " " + (c == d) + " " + c.equals(d));
  ```
- Qual é a diferença entre uma variável `final` que aponta para uma lista e uma lista imutável?
- Escreva de memória uma classe `Ponto` com construtor e `toString`.

**Estudar**
- Tipos primitivos vs referências, e o que fica na variável (o valor ou a referência).
- **Java sempre passa por valor**: quando o argumento é um objeto, o valor copiado é a referência. Revise o experimento da semana 1 (sessão 3).
- Autoboxing e o **cache de `Integer`** (`Integer.valueOf`, de -128 a 127).
- `null`, `NullPointerException` e as mensagens *helpful NPE* do Java moderno.

**Ler**
- [Oracle Tutorial — Passing Information to a Method](https://docs.oracle.com/javase/tutorial/java/javaOO/arguments.html)
- [Javadoc — Integer.valueOf(int)](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Integer.html#valueOf(int))

**Experimentos**
1. **(autoral)** Escreva um método `trocar(Ponto a, Ponto b)` que tenta trocar dois objetos, e outro que altera os campos. Explique qual funciona e por quê.
2. Rode o trecho do diagnóstico e explique o resultado com o Javadoc.
3. Provoque uma NPE em uma cadeia `a.getB().getC()` e leia a mensagem.

---

### Sessão 2 — Identidade de objeto, equals e hashCode

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- Identidade (`==`) vs igualdade (`equals`).
- O **contrato de `equals`**: reflexivo, simétrico, transitivo, consistente e `x.equals(null) == false`.
- O **contrato de `hashCode`**: objetos iguais devem ter o mesmo hash, e por que violar isso quebra `HashSet` e `HashMap` (lembre a semana 3).
- Comparar com `getClass()` vs `instanceof`, e o problema da simetria com herança.
- `Objects.equals` e `Objects.hash`.

**Ler**
- [Javadoc — Object.equals e Object.hashCode](https://docs.oracle.com/en/java/javase/21/docs/api/java.base/java/lang/Object.html#equals(java.lang.Object))
- *Effective Java*, itens 10 e 11.

**Praticar**
1. **(autoral)** Crie a classe `Produto(codigo, nome, preco)` **sem** `equals` e `hashCode`, coloque duas instâncias "iguais" em um `HashSet` e registre o tamanho. Depois implemente os dois e repita.
2. **Experimento:** implemente **só** o `equals` (sem `hashCode`) e mostre o `HashSet` falhando.
3. **Experimento:** use um campo mutável no `hashCode`, altere-o depois de inserir no `HashSet` e mostre que `contains` falha.
4. **(autoral)** Escreva testes JUnit que verificam as 5 propriedades do contrato de `equals` para a sua classe.

**Explicar sem consultar:** por que dois objetos com o mesmo `hashCode` não são necessariamente iguais, e por que isso não é um problema.

---

### Sessão 3 — Classes, encapsulamento e invariantes

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- O **invariante de classe**: a regra que deve valer sempre (por exemplo, o saldo nunca é negativo).
- Construtores que validam (*fail fast*), campos `private` e por que *getters/setters* automáticos podem quebrar o encapsulamento.
- **Cópias defensivas** de listas e datas recebidas ou devolvidas.
- Membros `static` vs de instância, e `final` em campos.
- A imutabilidade como forma de simplificar invariantes (prévia da semana 6).

**Ler**
- [Oracle Tutorial — Classes and Objects](https://docs.oracle.com/javase/tutorial/java/javaOO/index.html)
- *Effective Java*, itens 15 (minimizar acessibilidade), 17 (minimizar mutabilidade) e 50 (cópias defensivas).

**Praticar**
1. **(autoral)** Crie a classe `ContaBancaria` com depósito, saque e transferência. Invariantes: saldo ≥ 0 e valores positivos. Escreva testes que tentam quebrar cada invariante.
2. **(autoral)** Crie a classe `Turma` que recebe uma `List<Aluno>`. Mostre que, sem cópia defensiva, alterar a lista original altera a turma. Corrija e teste.
3. **(autoral)** Revise uma classe de um projeto seu ou da faculdade: ela tem invariantes? Eles estão protegidos? Registre 3 observações.

**Explicar sem consultar:** a diferença entre "o campo é `private`" e "o objeto está encapsulado".

---

### Sessão 4 — Interfaces, composição e polimorfismo

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- A interface como **contrato**, e os métodos `default` e `static` em interfaces.
- Classe abstrata vs interface.
- O polimorfismo e o *dynamic dispatch*: qual método é chamado é decidido em tempo de execução.
- **Composição vs herança:** o problema da classe base frágil.
- `sealed` interfaces (Java 17+) como hierarquia fechada.
- Pilar 10: a orientação a objetos como paradigma, e o que ela resolve e o que complica.

**Ler**
- [Oracle Tutorial — Interfaces and Inheritance](https://docs.oracle.com/javase/tutorial/java/IandI/index.html)
- *Effective Java*, itens 18 (composição em vez de herança), 20 (interfaces em vez de classes abstratas) e 64 (referenciar objetos pela interface).
- [JEP 409 — Sealed Classes](https://openjdk.org/jeps/409)

**Praticar**
1. **(autoral)** Crie a interface `Desconto` com 3 implementações (percentual, valor fixo e "leve 3 pague 2"). A classe `Carrinho` recebe o `Desconto` por **composição**. Teste cada uma.
2. **Experimento:** estenda `HashSet` para contar quantos elementos foram adicionados, sobrescrevendo `add` e `addAll`. Chame `addAll` com 3 itens e explique por que a contagem dá 6. Corrija usando composição (*Effective Java*, item 18).
3. **(autoral)** Reescreva o exercício 1 com uma `sealed interface` e um `switch` com *pattern matching*. Compare as duas abordagens.

**Explicar sem consultar:** quando você escolheria herança e quando escolheria composição, com um exemplo de cada.

---

### Sessão 5 — Exceções e organização de erros

**Tempo:** cerca de 50 min de estudo, 100 min de prática e 30 min de explicação.

**Estudar**
- A hierarquia `Throwable` → `Error` / `Exception` → `RuntimeException`.
- Exceções **checked** vs **unchecked**, e quando usar cada uma.
- `try/catch/finally`, **try-with-resources** e `AutoCloseable`.
- Exceções customizadas, **encadeamento de causa** (`new XException("msg", causa)`) e a leitura de `Caused by:` no stack trace.
- Antipadrões: engolir a exceção (`catch (Exception e) {}`), usar exceção para controle de fluxo e perder a causa original.
- Exceção vs valor de retorno (`Optional`, resultado) para falhas **esperadas**.

**Ler**
- [Oracle Tutorial — Exceptions](https://docs.oracle.com/javase/tutorial/essential/exceptions/index.html)
- *Effective Java*, itens 69 a 77.

**Praticar**
1. **(autoral)** Na `ContaBancaria`, troque os retornos booleanos por exceções de domínio (`SaldoInsuficienteException`). Decida entre checked e unchecked e **justifique**. Teste com `assertThrows`.
2. **(autoral)** Leia um arquivo CSV de produtos com try-with-resources. Linhas inválidas geram uma exceção com o número da linha e a causa original.
3. **Experimento:** mostre a ordem de execução de `try`/`catch`/`finally` com `return` dentro do `try`. O `finally` roda?
4. Pegue um stack trace real (da faculdade, de um projeto ou provocado por você) e anote: a exceção raiz, a linha de origem e o caminho de chamadas.

**Explicar sem consultar:** por que `catch (Exception e) { e.printStackTrace(); }` é um problema em código de produção.

---

### Sessão 6 — Revisão e miniaplicação Java sem framework

**Tempo:** cerca de 30 min de revisão e 150 min de miniaplicação, incluindo o registro.

**Revisão ativa:** explique de memória a passagem por valor, o contrato de equals/hashCode, os invariantes, composição e checked vs unchecked. Depois confira nas suas notas.

**Miniaplicação (sem Spring; IA só em modo acelerador para boilerplate).** Construa um **controle de estoque** de console em `exercicios/semana-05/estoque/`:
- O `Produto` com `equals`/`hashCode` coerentes e o `Estoque` com invariantes (quantidade ≥ 0).
- As operações: cadastrar, dar entrada, dar saída (com exceção de domínio), buscar por código e listar.
- Uma interface `Repositorio` com implementação em memória (`HashMap`), pensada para trocar depois.
- Testes JUnit para cada regra.
- Um README com as decisões: a estrutura escolhida, checked vs unchecked e o uso de composição.

Esta aplicação será **estendida na semana 6**.

---

## Entregável da semana
O projeto Java simples (estoque) com testes e uma explicação de igualdade e coleções.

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
