# Subrotinas


 Sub Rotinas são trechos de código para o qual podemos pular arbitrariamente e retornar depois, geralmente são utilizadas para automatizar tarefas que precisam ser feitas varias vezes, de maneira que ao invés de ficar reescrevendo os procedimentos é possível apenas "pular" para a subrotina quando necessário.

  Uma Subrotina pode receber parâmetros, porem não pode retornar nenhum valor, sendo que elas devem ser chamadas sempre fora de uma expressão matemática (ao contrario das funções).

  Os parâmetros são passados via Stack e podem ser passados por Valor ou por Referencia, sendo que parâmetros passados por referencia podem ser acessados como um Array, funcionando de maneira muito Similar a ponteiros.

```VB
do
subrotina(i,j)
loop


Sub subrotina (Byval x as integer, Byref y as integer)

'[... codigo ...]

End Sub
```


# Funções

  As funções, são muito similares a subrotinas, porem ao contrario destas, elas podem retornar valores, sendo que uma função deve sempre ser chamada dentro do escopo de uma expressão matemática, sendo também necessário especificar em sua declaração que tipo de valor a função retorna.

```VB
do
var = funcao_soma(i,j)
loop


Function funcao_soma(Byval x as integer, Byval y as integer) as Integer

return x+y

End Function
```

  O casting automático de variáveis funciona tanto para os parâmetros passados para as funções/subrotinas, quanto para os valores de retorno, então um valor passado como parâmetro será automaticamente convertido para o Data Type requerido por aquela função/Subrotina. Exemplo:

```VB
dim x as long

do
'x é do tipo Long, porem será convertido automaticamente para Integer antes de ser passado como parâmetro
var = twice(x) 
loop


Function twice(Byval J as integer) as Integer

return J*2

End Function
```




