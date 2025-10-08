# Entendendo as Funções
<br>
Uma função em JavaScript é um bloco de código com um conjunto de instruções que realiza uma tarefa específíca.
<br>
<br>
Toda vez que vocẽ quiser repetir uma mesma tarefa, pode utilizar a mesma função quando e quantas vezes forem necessárias.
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
Primeiro, utilizaremos a palavra reservada __function__ (que será o nosso ponto de partida). A seguir, dê um __nome__ à função, e entre parênteses __()__ declare os paramêtros dentro da função. Entre chaves __{}__, escreva o bloco de código dessa função.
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
Ela é reconhecida pelo JavaScript antes mesmo de ter sido executada, então vocẽ pode fazer a _chamado da função_ antes de declará-la no código.
<br>
<br>

# Função Expressa/Expression
<br>
Em relação à função expressa, é quando vocẽ guarda a _função_ dentro de uma _variável_. Nesse caso, a função será "expressa" como um valor.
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

# Funçao de Flecha/Arrow
<br>
Já a função de flecha é uma versão resumida e modernizada da função expressa. Nós apenas utilizamos a "flecha" _=>_ no lugar da palavra reservada _function_.
<br>
<br>

> Exemplo

```js
const meunome = eu => console.log("Eu me chamo " + eu + "!");
meunome("Kleverson");
```

<br>
<br>
Atenção: se houver mais de uma linha de código no bloco de código, vocẽ não poderá dispensar as chaves {}.
