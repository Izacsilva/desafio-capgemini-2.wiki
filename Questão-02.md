# Questão 2

Dado um vetor de inteiros **n** e um inteiro qualquer **x**. Construa um algoritmo que determine o número de elementos pares do vetor que tem uma diferença igual ao valor de **x**.

## Exemplo:

**Entrada:**

```
n = [1, 5, 3, 4, 2]

```


**Saída:**
```
3

```

**Explicação:**

Existem 3 pares de inteiros no vetor com uma diferença de **2**: `[5, 3], [4, 2] e [3, 1].`

## 📝 Solução

```javascript


function qtdePares(lista, x) {
    quantosPares = 0;

    qtde = lista.length;
    
   // Interando nos elementos da lista e escolhendo os pares.
   for (let i = 0; i < qtde; i++) {     
       
       for (let j = i+1; j < qtde; j++) {
           if (lista[i] - lista[j] == x || lista[j] - lista[i] == x ) {
            quantosPares++;
           }
       }

   }

   return quantosPares;
   
}

// No mesmo documento um evento que coleta o valor dos inputs e uma função que imprime um elemento no corpo do html.

print(mediana) {...}

```


