# Declarando Variáveis e Estruturas de Dados
  
  A sintaxe do NEXTBasic é levemente inspirada no Visual Basic .NET, logo muitas estruturas gramaticais são muito parecidas, por exemplo para declarar uma variável do tipo inteira:

```VB
Dim variavel as integer
```

  Variáveis declaradas dentro de funções ou subrotinas serão sempre locais (alocadas no Stack e por tanto destruídas ao termino da execução da função/Subrotina), a menos que sejam declaradas usando a tag "Global" ao invés de "Dim", nesse caso as variáveis passam a serem Globais, independente de onde sejam declaradas. Já variáveis declaradas fora de funções/Subrotinas serão alocadas no Heap e por tanto serão visíveis em qualquer parte do código a partir do ponto onde são declaradas.

  Os tipos de Variáveis suportados Nativamente pelo NEXTBasic são:
|     Tipo    |Tamanho|
| ----------- | ----- |
|Byte|8 Bits |
|Integer/Word |16 Bits|
|Fixed|16 Bits|
|Long|32 Bits|

  Variáveis Fixed podem representar valores de 0.00 até 511.99 caso sejam Unsigned ou -255.00 até +255.99 caso sejam Signed, Por padrão uma Variável declarada é definida automaticamente como Unsigned, a menos que a Tag "Signed" seja inserida antes do tipo da variável.
```VB
Dim variavel as Signed integer
```
  Vetores e matrizes Bidimensionais são suportadas também, sendo que usamos sempre Colchetes '[' ']' para nos referirmos aos elementos da Matriz
```VB 
Dim vetor[10] as integer
Dim matriz[10,10] as long
```

  Também é possível declarar estruturas de dados por meio da tag 'Structure', sendo necessário nesse caso usar a tag "new" ao declarar um elemento pertencente a essa estrutura

```VB
Structure Sprite
 dim x as integer
 dim y as integer
 dim z as integer
End Structure
```
  Nesse caso usamos "." (ponto) para nos referirmos a cada elemento da estrutura

```VB
Dim character as new Sprite
character.x = 0
```  

  É possível declarar matrizes de estruturas de dados, porem apenas matrizes unidimensionais por enquanto. 

# Casting

  O casting de variáveis é feito automaticamente pelo compilador sempre que variáveis de tipos diferentes são misturadas em expressões matemáticas ou operações de atribuição de valor, sendo que a variável de tipo diferente é convertida automaticamente (assim que é lida da memoria) para o tipo da variável no qual será salva o valor resultante da operação.

  Por exemplo, ao misturar variáveis Fixed em uma operação em que o resultado será salvo numa variável do tipo Inteira, o compilador vai converter para inteiro os valores das variaveis envolvidas assim que elas forem lidas da memoria (no caso de variáveis fixed isso é feitos descartando o valor após o ponto, ou estendendo/contraindo o Data Wide da variável nos demais tipos). 

```VB
dim _fixed_1 as fixed = 3.5
dim _fixed_2 as fixed = 8.5
   
dim var_int as integer = _fixed_1 + _fixed_2 ' Neste caso o valor salvo em var_int é 11, resultado de 8 + 3
```   
  O Casting pode ser feito manualmente também, usando funções especificas do sistema, sendo que apenas o resultado de retorno da função sera convertido, por exemplo:

```VB
dim var_int as integer = _fixed( _fixed_1 + _fixed_2 ) '  Neste caso o valor salvo em var_int é 12, resultado de 8.5 + 3.5
```	
  Usando a Função _Fixed() os valores serão calculados como sendo de ponto fixo e apenas o resultado retornado pela função sera convertido para inteiro, funções similares estão disponíveis para outros data types _byte(), _long, etc...

IMPORTANTE:

 O casting automático de variáveis NÃO se aplica a operadores Bit Wise(AND, OR, XOR, ~, <<, >>, etc.), apenas a operadores matemáticos básicos (+, -, *, /) e de comparação (= , > , <> , >=, etc.)

