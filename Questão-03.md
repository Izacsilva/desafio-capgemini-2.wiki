# Questão 03

Um texto precisa ser encriptado usando o seguinte esquema. Primeiro, os espaços são removidos do texto. Então, os caracteres são escritos em um grid, no qual as linhas e colunas tem as seguintes regras:

√T<=linha<=coluna<=√T.

- Considere T, como o tamanho do texto.
- Se certifique de que linhas x colunas>= T.
- Se múltiplos grids satisfazem as condições, escolha aquele com a menor área.

Escreva um algoritmo que ao receber uma string **s**, mostre a mensagem encriptada de acordo com as regras descritas.

## Exemplo:

**Entrada:**

**s** = `'tenha um bom dia'`


**Saída:**

```
taoa eum nmd hbi

```


**Explicação:**

Depois de remover os espaços, a string tem 13 caracteres. √13 está entre 3 e 4, então a string é rescrita na forma de um grid com 4 linhas e 4 colunas:

```
tenh
aumb
omdi
a
```
> O resultado é obtido ao mostrar os caracteres de cada coluna, com um espaço entre as colunas de texto. A mensagem encriptada é obtida ao mostrar os caracteres de cada linha com um espaço entre as colunas.

## 📝 Solução

```javascript

function Encrypt(string) {

    let arrayStr = []; // Array que os caracteres a cada interação.
    let strSEspaço = string.split(" ").sort((a, b) => a - b).join("") // remove os espaços.
    let strLength = strSEspaço.length; // Quantidade de caracteres.
    let colunXY = Math.ceil(Math.sqrt(strLength)); // Raiz quadrada do tamanho da string(√T)
    let txtEncrypt = ""; // Armazena o resultado da criptografia.

    // Loop intera na string, fatiando o texto e salvando na variável txtEncrypt
    for (var i = 0; i < strLength; i = i + colunXY) {
        arrayStr.push(strSEspaço.slice(i, i + colunXY));
    }

    for (let i = 0; i < colunXY; i++) {
        for (let j = 0; j < colunXY; j++) {
            if (arrayStr[j][i] != undefined) {
                txtEncrypt += arrayStr[j][i]
            }
        }
        txtEncrypt += " "
    }
 

    return txtEncrypt
}


```