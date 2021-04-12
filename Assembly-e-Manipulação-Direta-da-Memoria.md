

   O NEXTBasic oferece diversas ferramentas para facilitar a inserção de rotinas em assembly no Source Code, isso pode ser feito importando diretamente um Arquivo `.asm` como explicado aqui [Importando Arquivos Externos](https://github.com/AlcaTechStudio/Alcatech_NextBasicMC68000/wiki/Importando-Arquivos-Externos)

  Existem diversas outras formas, como usar a função _asm() para incluir uma intrução em assembly de maneira inline, por exemplo:

```VB
_asm("Move.l D0,D1")
``` 

  Para se inserir mais de linha pode se usar as tags '_asm_block #__' e '__# _asm_block_end'

```VB
_asm_block #__

; Código em Assembly

__# _asm_block_end
``` 

 Alem desses recursos ainda é possível manipular diretamente registradores do sistema e posições de memoria por meio das funções push() e pop() e peek() e poke(), respectivamente.  Por exemplo, para declarar uma Função em Assembly que recebe como parâmetro valores nos registradores D0 e D1 do MC68000 e devolve o resultado no Registrador D5 podemos usar:

```VB
Function funcao_asm(Byval v1 as word, Byval v2 as word) as word
 push( v1 as word, "D0") 'Salva o valor de V1 em D0
 push( v2 as word, "D1") 'Salva o valor de V2 em D1

_asm_block #__
;[...] Codigo em Asm
__# _asm_block_end

return Pop( "D5" as Word) 'Retorna o resultado da função em ASM salvo em D5

End Function
```

 O comando push deve ser usado com cautela, pois caso o data type da variável "pushada" para o registrador for diferente do valor especificado no comando Push() o compilador vai tentar fazer o casting e para isso geralmente o registrado D0 é utilizado, o que significa que o valor dele será Sobrescrito! Exemplo:

```VB
dim x as long
dim y as integer

push( x as long, "D0" ) 'D0 contem X
push( y as long, "D1" ) 'D0 contem Y, pois ele é usado para fazer o casting (estender o valor de Y de integer para Long antes de salvar em D1)
```
  Um jeito de burlar esse problema é usar os registradores de menor valor por ultimo quando for usar o comando Push, ou usar-los na ordem "inversa" começando pelos registradores mais altos (D6,D5,D4, etc.) deixando os registradores mais baixos (D0 e D1  principalmente) para o compilador realizar as operações matemáticas necessárias. 


  É possível acessar variáveis e Labels declaradas em Basic direto no código em assembly, bastando saber o nome da variável e se ela é Global ou Local, se ela for global basta adicionar "\_global_\" ao nome da Variável, para variáveis locais adicionamos "\_local_\" porem, variáveis locais são acessadas sempre por meio do registrador de Frame Pointer (registrador A6), Exemplo:

  Para salvar uma variável Global 'x' no Registrador D0:
```asm
move.w _global_x,D0
```
  Para uma variável local 'y' fazemos o acesso via displacement do Frame Pointer:
```asm
move.w _local_y(A6),D0
```

  Para pular para qualquer trecho do código em Basic, basta usar o nome da Label/Função/Subrotina já que o NextBasic não altera nem adiciona nada aos nomes das labels.
```asm
 jmp Nome_Label  
```

  Também é possível manipular diretamente Basic posições de memoria por meio das funções peek() e poke(), sendo necessário apenas especificar o data wide dos dados que vamos ler ou gravar e o endereço da memoria:

```VB
x = peek(&hA00104 as byte) ' Lê um Byte do Endereço &hA00104
poke(x as byte , &hA00104) ' Grava o valor de X no Endereço &hA00104
```

  Outra forma Eficaz de acessar diretamente a memoria é por meio do comando sysreg, ele permite "declarar uma variável" vinculada diretamente a um endereço especifico de Memoria e manipular esse endereço referenciando essa variável. Por exemplo:
```VB
Sysreg VDP_CTRL  as integer at &hC00004 'Declara uma variável associada ao endereço do Registrador de controle do VDP

dim status_reg_value as integer = VDP_CTRL 'Lê o Estado do registrador de Status do VDP
```





