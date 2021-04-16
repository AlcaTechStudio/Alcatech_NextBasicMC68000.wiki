 A atribuição de valores é feita especificando uma variável, um operador de atribuição e uma expressão matemática.

  Dentro das expressões matemáticas temos os seguintes operadores matemáticos/booleanos:
|Operador| Definição|
| -----  | ----------------------------------------------------------------------------------------- |
|+    | Soma|
|-     | Subtração|
|*    | Multiplicação|
|/     | Divisão com maior precedência que a multiplicação (é realizada antes da multiplicação)|
|\     | Divisão com menor precedência que a multiplicação (é realizada depois da multiplicação)|
| MOD | Resto de divisão|
|~    | Not Bitwise|
|<<  | Deslocamento para a esquerda|
|>>  | Deslocamento para a direita|
|and | Operador bitwise and|
|or   | Operador bitwise or|
|xor | Operador bitwise xor (or exclusiva)|
|not | Operador 'Not' retorna um valor verdadeiro caso o valor testado seja falso|
|>    | Operador maior (retorna verdadeiro se o termo da esquerda for maior que o da direita)|
|<    | Operador menor (retorna verdadeiro se o termo da esquerda for menor que o da direita)|
|<>  | Operador diferente (retorna verdadeiro se o termo da esquerda for diferente ao da direita)|
|=    | Operador igual (retorna verdadeiro se o termo da esquerda for igual o da direita)|
|>=  | Operador maior/igual (retorna verdadeiro se o termo da esquerda for maior/igual o da direita)|
|<=  | Operador menor/igual (retorna verdadeiro se o termo da esquerda for menor/igual o da direita)|

   E os operadores de atribuição podem ser:
|Operador| Definição|
| -----  | ----------------------------------------------------------------------------------------- |
|  = | Igual, resolve a expressão matemática e atribui o valor a variável|
|+=  |Mais Igual, resolve a expressão matemática e soma ao valor a variável|
|-=  | Menos  Igual, resolve a expressão matemática e subtrai do valor a variável|
|*=  |Mult. Igual, resolve a expressão matemática e multiplica pelo valor a variável|
|/=  | Div Igual, resolve a expressão matemática e divide com o valor a variável|
|\=  | Div Igual, resolve a expressão matemática e divide com o valor a variável|
| \|=  | OR igual, resolve a expressão matemática e realiza a operação Or com o valor a variável|
|&= |AND igual, resolve a expressão matemática e realiza a operação and com o valor a variável |
|^=  |XOR Igual, resolve a expressão matemática e realiza a operação xor com o valor a variável|
|~= | NOT Igual, resolve a expressão matemática, inverte o valor e salva na variável.|
|<<= | LShift Igual, resolve a expressão matemática e desloca para a esquerda o valor da variável|
|>>= | RShift Igual, resolve a expressão matemática e desloca para a direita o valor da variável|

 Exemplo de uso:
```VB
 var <<= 2 + 3  'Equivalente à var = var << (2 + 3) 
  x  &= 256     'Equivalente à x = x and 256  
```
  A precedência de operadores existe, sendo que as quatro operações matemática sempre tem a maior precedência em comparação com os outros operadores. Então na expressão

```VB
 x =  y AND x+2 'x será somado com 2 e então será realizada a operação AND com Y
```

  Na expressão:

```VB
x = ~ x + y 'x será somado com y e o resultado será invertido.
```

A precedência exata dos operadores é dada pela ordem: OR, XOR, AND, NOT(), ~, 'operadores de comparação', operações de shift '<<' '>>', +, -, MOD, \, *, / (sendo que os últimos operadores dessa lista tem a maior precedência, então são executados primeiro).

  O uso de parênteses para estabelecer a ordem de precedência dos cálculos é incentivado, já que isso não afeta o desempenho do código gerado (na verdade é até bom, pois evita a saturação dos registradores em cálculos com múltiplos operadores associativos). 

Quando uma operação de atribuição é iniciada o compilador avalia o data type da variável onde será salvo o resultado, e utilizara esse data type como referencia para resolver a expressão matemática, sendo que caso uma variavel de tipo diferentes seja utilizada na expressão matematica o seu valor é convertido para o DataType da varivel de destino no momento em que ela é lida da memoria, para mais informações sobreo casting de variáveis no NEXTBasic acesse: [Variáveis e Estruturas de Dados](https://github.com/AlcaTechStudio/Alcatech_NextBasicMC68000/wiki/Vari%C3%A1veis-e-Estruturas-de-Dados)