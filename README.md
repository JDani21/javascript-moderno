# JavaScript Moderno - Conceitos Fundamentais

Este repositório contém exemplos e exercícios sobre recursos importantes do JavaScript moderno (ES6+), incluindo Arrow Functions, Arrays, método `.map()`, Destructuring, Classes, Objetos e Herança.

---

# 📌 Conteúdo

- Arrow Functions
- Arrays
- Método `.map()`
- Destructuring Arrays
- Objetos
- Classes
- Método Constructor
- Herança

---

# 🚀 Arrow Functions

Arrow Functions são uma forma mais curta e moderna de escrever funções em JavaScript.

## Sintaxe

```javascript
const soma = (a, b) => {
    return a + b;
};
```

Forma simplificada:

```javascript
const soma = (a, b) => a + b;
```

### Exemplo

```javascript
const saudacao = nome => `Olá, ${nome}!`;

console.log(saudacao("Danilo"));
```

---

# 📚 Arrays

Arrays são estruturas utilizadas para armazenar múltiplos valores em uma única variável.

```javascript
const frutas = ["Maçã", "Banana", "Laranja"];
```

Acessando elementos:

```javascript
console.log(frutas[0]);
```

---

# 🔄 Método .map()

O método `.map()` percorre todos os elementos de um array e retorna um novo array com os valores transformados.

## Exemplo

```javascript
const numeros = [1, 2, 3, 4];

const dobro = numeros.map(numero => numero * 2);

console.log(dobro);
```

### Saída

```javascript
[2, 4, 6, 8]
```

---

# 🎯 Destructuring Arrays

Destructuring permite extrair valores de arrays de forma simples e organizada.

## Exemplo

```javascript
const cores = ["Azul", "Verde", "Vermelho"];

const [primeira, segunda, terceira] = cores;

console.log(primeira);
```

### Saída

```javascript
Azul
```

---

# 📦 Objetos

Objetos armazenam informações através de propriedades e métodos.

## Exemplo

```javascript
const pessoa = {
    nome: "Danilo",
    idade: 20
};

console.log(pessoa.nome);
```

---

# 🏗️ Classes

Classes são modelos utilizados para criar objetos.

## Exemplo

```javascript
class Pessoa {
    constructor(nome, idade) {
        this.nome = nome;
        this.idade = idade;
    }
}
```

---

# 🔨 Método Constructor

O método `constructor()` é executado automaticamente quando um objeto é criado.

## Exemplo

```javascript
class Produto {
    constructor(nome, preco) {
        this.nome = nome;
        this.preco = preco;
    }
}

const produto = new Produto("Notebook", 3500);
```

---

# 🌳 Herança

A herança permite que uma classe reutilize características de outra classe.

## Exemplo

```javascript
class Animal {
    constructor(nome) {
        this.nome = nome;
    }

    emitirSom() {
        console.log("Som genérico");
    }
}

class Cachorro extends Animal {
    emitirSom() {
        console.log("Au Au!");
    }
}

const dog = new Cachorro("Rex");

dog.emitirSom();
```

### Saída

```javascript
Au Au!
```

---

# 🎓 Conclusão

Esses conceitos são fundamentais para o desenvolvimento moderno em JavaScript e servem como base para frameworks e bibliotecas como React, Vue e Angular.

Ao dominar Arrow Functions, Arrays, `.map()`, Destructuring, Objetos, Classes e Herança, você estará preparado para escrever códigos mais limpos, organizados e eficientes.

---

## 👨‍💻 Autor

**Danilo**
