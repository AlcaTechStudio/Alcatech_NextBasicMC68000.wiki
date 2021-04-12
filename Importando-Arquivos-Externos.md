
  O NEXTBasic é capaz de importar arquivos de código fonte externos, basicamente em 3 formatos:

`.ASM` - Arquivo de código fonte em Assembly, é adicionado ao Assembly resultante da compilação no exato local onde é inserido no código em Basic

`.NBS (ou .VB)` - Arquivo de Código fonte em Basic, estes arquivos são inseridos no código principal na posição em que são importados na hora da compilação.

`.NBH` - Arquivos Header que são adicionados ao inicio do Código fonte em Basic Antes da compilação, estes arquivos são bons para armazenar definições usando o comando Equal e declaração formais de variáveis globais (sem atribuição de valor) que são visíveis em qualquer parte do código.

  Qualquer outro Arquivo adicionado ao código fonte será incluído como um Binário (Raw Binary).

  Para importar um arquivo usamos o comando "imports", sendo que o NEXTBasic é capaz de enxergar arquivos no diretório onde esta salvo o arquivo de código fonte ou na pasta "System" dentro do diretório onde se encontra o compilador, a pasta system geralmente é usada para armazenar bibliotecas e arquivos padrão do sistema, comuns a todos os projetos.

```VB
Imports "\system\genesis_std.nbs" ' Importa a biblioteca Genesis Estandard na pasta system do compilador
Imports "\sprites.bin"            ' Importa um arquivo binario chamado "Sprites" no diretorio do source code
```

  Para arquivos importados como Binário ainda é possível usar diretivas para definir a posição deles no arquivo de saida resultante da compilação, alinhamento da memoria ou até mesmo definir um endereço absoluto onde eles serão posicionados (usem com cautela).
  As seguintes diretivas estão disponíveis na versão atual do NEXTBasic:

   `-o Para inserir o arquivo importado num endereço absoluto de memoria especificado em Hexadecimal`

   `-e Força o alinhamento do arquivo importado com um endereço par de memoria`

   `-u Força o alinhamento dos dados após o arquivo importado com um endereço par de memoria`

   `-f Envia o arquivo importado para o final do source file`

   `-a alinha o arquivo importado com um valor especificado pelo programador`

  Caso os parâmetros sejam omitidos, o compilador ira importar o arquivo e alinha-lo com um endereço par da memoria automaticamente.
 Exemplo de uso:

```VB
'Importa data.bin no endereço $4ffff e força o alinhamento dos dados após esse arquivo com um endereço par da memoria
import "\data.bin , -o 4FFFF , -u " 
```




