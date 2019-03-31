Bem vindo a Wiki do Java URL Extractor!

* Filtros
O Java URL Extractor ele possui um sistema de filtros que facilita a obtenção dos links

1. Tag

O filtro tag é usado caso queira pesquisar por Tag, no caso escolha a opção Tag e informe digite a desejada.

2. Atributos

O filtro Atributos é usado caso queira pesquisar por Atributo, o procedimento é o mesmo da Tag.

3. Atributos + Contains

Esse filtro é usado caso queira escolher por atributo e caso tenha uma noção de uma parte da url. Nesse momento,
escolha o filtro e na caixa de texto use a seguinte sintaxe:

> atributo=parteDoConteudo 

O Atributo é o nome do atributo, geralmente href.

O 'parteDoConteudo' é qualquer texto que voçê saiba que a url possui.

É nescessario o simbolo de igual '=' para separar as duas partes. Qualquer outro caractere, seguido do espaço irá ser parte de um dos membros, veja o exemplo:

> href=almanaque

Maneira correta, o atributo é 'href' e parte do conteudo é 'almanaque'

> href = almanaque

Maneira errada, o atributo é 'href ' e parte do conteudo é ' almanaque', note os espaços.

> href-almanaque

Maneira errada, o separador nao existe e um erro ocorrerá no programa.
