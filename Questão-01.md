# Desafio Academia Capgemini - Questão 1

## Questão 1

A mediana de uma lista de números é basicamente o elemento que se encontra no meio da lista após a ordenação. Dada uma lista de números com um número ímpar de elementos, desenvolva um algoritmo que encontre a mediana.

**Exemplo:**

**Entrada**

```
arr = [9, 2, 1, 4, 6]
```

**Saída**
```
4
```
## 📝 Solução


```javascript

// Recebemos como argumento na nossa função um array, que obtemos através dos input(entrada de dados) no html.

function encontraMediana(arr) {

 // usamos o método sort() para ordenar os números e os argumentos no sort() para garantir uma ordem perfeita.
    let lista = arr.sort((a, b) => a - b);
    
    let meio = Math.floor(lista.length / 2);
    
// Para encontrar a mediana vamos verificar se ela o resto da divsão é diferente de zero.
// Também temos um médoto no nosso objeto teste() para testar se o valor é ímpar.

    let mediana = lista.length % 2 !== 0 ? lista[meio] : (lista[meio - 1] + lista[meio]) / 2;

    return mediana;

}

// No mesmo documento um evento que coleta o valor dos input e uma função que imprime um elemento no corpo do html.

print(mediana) {...}



```