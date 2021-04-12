  O NEXTBasic gera a Vector Table (caso a diretiva -v seja passada como argumento para o compilador) e o inicio do código é definido para depois da label "inicio_src:" Essa label foi inserida dentro do arquivo "genesis_header.asm", pois quando compilamos para o Mega Drive/Genesis obrigatoriamente temos que colocar no inicio da ROM o Header contendo os dados da ROM, bem como a verificação de segurança de Trademark da Sega (tudo isso é feito automaticamente no arquivo genesis_header.asm).  Porem caso você não utilize o arquivo genesis_header.asm será necessário inserir a label "inicio_src:" manualmente para marcar o inicio do seu código.

  Para definir um ponto para onde o programa deve saltar ao ocorrer uma exception, basta criar uma subrotina sem parâmetros, com o mesmo nome referenciado na vector table.
 Exemplo: para criar uma subrotina para onde o programa deve saltar sempre que ocorrer uma Interrupção de nível 7 (Interrupção Vertical no caso especifico do Mega Drive/Genesis) podemos usar esse código:

```VB
sub isr_07_vector()
'[...] 
end sub
```
  Caso os vetores não sejam especificados no código eles serão inseridos sempre ao final do source code, sendo que as interrupções são seguidas da instrução RTE, já as demais exception's e Traps convergem para um Loop infinito caso ocorram!

  A lista completa da Vector Table:
|Nome de Cada Exception|
| -------------------- |
|isr_buserror|
|isr_addreserror|
|isr_illegalinstruction|
|isr_divisionbyzero|
|isr_chk|
|isr_trapv|
|isr_privilegeviolation|
|isr_Errortrap|
|isr_01_vector|
|isr_02_vector|
|isr_03_vector|
|isr_04_vector|
|isr_05_vector|
|isr_06_vector|
|isr_07_vector|
|trap_00_vector|
|trap_01_vector|
|trap_02_vector|
|trap_03_vector|
|trap_04_vector|
|trap_05_vector|
|trap_06_vector|
|trap_07_vector|
|trap_08_vector|
|trap_09_vector|
|trap_10_vector|
|trap_11_vector|
|trap_12_vector|
|trap_13_vector|
|trap_14_vector|
|trap_15_vector|






