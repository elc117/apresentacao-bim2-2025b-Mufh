### Etapa 1 - Analise o código de SharedCounter.java. Identifique qual deve ser a saída correta após as operações realizadas.

### Etapa 2 - Compile o programa SharedCounter.java.

### Etapa 3 - Execute a classe principal mais de uma vez, até obter um resultado diferente do esperado (errado!).

Comecei pela etapa 2 e 3, compilando o código obtive os seguintes resultados:

![alt text](result_1.gif)

Voltando para a etapa 1, analiso o código bloco por bloco

De início tem um contador encapsulado:

![alt text](image-2.png)

Tem a criação de um worker (thread) que usa o metodo do contador pra fazer um calculo só pra deixar a thread ocupada:

![alt text](image-3.png)

Na main ele cria um contador de variavel C e duas threads para rodar o contador na mesma variável (C), cada thread tem que contar até mil.

![alt text](image-4.png)

Então tem duas threads trabalhando na mesma coisa, contar até mil na variável C.

Batendo o olho e já se entende qual era o resultado esperado **(2000)** 

Mas na saida sempre vem `1995, 1999, 1998... 2000`

### Etapa 4 - Corrija o problema, identificando a classe do objeto compartilhado e o código que deve ser executado em **exclusão mútua**.

A chave a era entender a **exclusão mútua** (apenas um processo ou thread possa acessar um recurso compartilhado por vez, impedindo conflitos), mas deixei passar.

Pensei até que tinha a ver com a variável `C` ser usada pelas 2 threads mas não faz muito sentido visto que a ideia é programacao concorrente.

No material da disciplina tinha:

<u>**“Condição de corrida:** concorrência no acesso a recursos compartilhados provoca diferentes resultados, dependendo da ordem”

“Resultados possivelmente indesejados / inconsistentes (bug difícil de identificar e corrigir!)”</u> *<-- essa parte é verdade*

No código o recurso compartilhado é o `increment` do counter

![alt text](image.png)

Ao invés de ler o resto do material da aula eu utilizei a técnica **Bruteforce.**

Mexi no código sem pensar muito.. até que fiz um teste que nem compila mas a IDE fez a seguinte recomendação: 

![alt text](lolz.png)

Esse `Synchronized` torna a operação atômica (indivisível)

O count na verdae é uma operação de 3 etapas: ler a memória, incrementar e escrever o novo valor.

O `Synchronized` deixa a operação indivisível, então a thread só larga o trabalho quando as 3 etapas forem concluídas caso ocorra um `Context Switch`.

### Etapa 5 - Execute o programa novamente, mais de uma vez, para verificar se a correção funcionou. 

![alt text](Compila_errado.gif)

Alterando para public 

![alt text](Compila_certo.gif)


Por que não usa synchronized sempre?

Pelo jeito causa overhead: https://www.oreilly.com/library/view/java-performance-tuning/0596000154/ch10s04.html

### 🚨Atenção🚨

Nesse código eu só usei sync na escrita e funcionou, pelo jeito isso não é boa prática (happens-before)

![alt text](image-1.png)

### Ponto fácil

Entender que o resultado deveria ser 2000.

### Ponto Difícil:

Entender que a causa do problema é por conta do context switch durante o increment.

### Para nerds:

*Solução moderna pro contador*

```java 
AtomicInteger incrementAndGet()
```

https://www.geeksforgeeks.org/java/atomicinteger-incrementandget-method-in-java-with-examples/

**Happens-before relationship** *(dificil)*

`Synchronized` é a solução "clássica", mas pra um contador simples é meio overkill por que de lock na memoria eh muito pesado

https://www.geeksforgeeks.org/java/happens-before-relationship-in-java/

### Referências:

https://liascript.github.io/course/?https://raw.githubusercontent.com/AndreaInfUFSM/elc117-2025b/main/classes/28/README.md#12
