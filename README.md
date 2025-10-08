# Entendendo as Funções
<br>
Uma função em JavaScript é um bloco de código com um conjunto de instruções que realiza uma tarefa específíca.
<br>
<br>
Toda vez que você quiser repetir uma mesma tarefa, pode utilizar a mesma função quando e quantas vezes forem necessárias.
<br>
<br>
A vantagem disso é que vocẽ evita a repetição de linhas de código e mantém seu programa mais leve e organizado.
<br>
<br>

# Função Declarada/Declaration
<br>
Uma função declarada é a maneira mais comum e tradicional de criar uma função em JavaScript.
<br>
<br>
Primeiro, utilizaremos a palavra reservada function (que será o nosso ponto de partida). A seguir, dê um nome à função, e entre parênteses () declare os paramêtros dentro da função. Entre chaves {}, escreva o bloco de código dessa função.
<br>
<br>

> Exemplo

```js
meunome("Kleverson");

function meunome(eu) {
  console.log("Eu me chamo " + eu + "!");
  }
```
<br>
<br>
Ela é reconhecida pelo JavaScript antes mesmo de ter sido executada, então vocẽ pode fazer a chamada da função antes de declará-la no código.
<br>
<br>

# Função Expressa/Expression
<br>
Em relação à função expressa, é quando vocẽ guarda a função dentro de uma variável. Nesse caso, a função será "expressa" como um valor.
<br>
<br>

> Exemplo

```js
const meunome = function(eu) {
  console.log("Eu me chamo " + eu + "!");
  }
meunome("Kleverson");
```

<br>
<br>

# Função de Flecha/Arrow
<br>
Já a função de flecha é uma versão resumida e modernizada da função expressa. Nós apenas utilizamos a "flecha" => no lugar da palavra reservada function.
<br>
<br>

> Exemplo

```js
const meunome = (eu) => console.log("Eu me chamo " + eu + "!");
meunome("Kleverson");
```

<br>
<br>
Atenção: se houver mais de uma linha de código no bloco de código, vocẽ não poderá dispensar as chaves {}.
