## Introdução

Padrões de projeto relacionados a Engenharia de Software são boas soluções que já foram aplicadas e mostraram ser eficiente. Essas soluções se consolidam por resolverem problemas recorrentes relacionados ao contexto do software, tanto no seu desenvolvimento quanto sua manutenção. Padrões são boas párticas que estão formalizadas, ou seja, há um modelo genérico de como resolver determinado problema. Os padrões de projetos GOF(Gang of Four) se constituem de 23 padrões, estes divididos em três subcategorias. As categorias são: criacional, estrutural e comportamental.

Este documento trata os padrões GoF que a equipe conseguiu identificar e foram implementados. Cada um está listado e possui sua especificação a seguir.

## Builder

### Onde foi implementado


## Composite
A intenção do Padrão de projeto Composite é compor objetos em estruturas de árvore para representar hierarquia partes-todo, deste modo, permite aos clientes tratarem de maneira uniforme objetos individuais e composições de objetos.

#### Onde foi implementado
O composite foi amplamente utilizado na interface de usuário.[...]

## Decorator
A intenção do Padrão de projeto Decorator é agregar, dinamicamente, responsabilidades adicionais a objetos, ou seja, fornecer uma alternativa flexível ao uso de subclasses para extensão de funcionalidades.

#### Onde foi implementado
A utilização no projeto ocorreu através dos filtros de voos, onde foi necessário criar algumas condições para verificar o período do voo, ou seja, no nosso contexto era necessário mostrar, somente o(s) período(s) - manhã, tarde, noite - que o viajante, que está procurando voos, filtrou para busca.

## Facade 

### Onde foi implementado

## Observer
A intenção do Padrão de projeto Observer é definir uma dependência um para muitos entre objetos, de maneira que quando um objeto muda de estado todos os seus dependentes são notificados e atualizados automaticamente.

#### Onde foi implementado
Para a implementação do Filtro de voos, em que o viajante pode filtrar os voos de acordo com um determinado período do dia (manhã, tarde e noite), foi utilizado o padrão Observer, em que ao selecionar o check-box com a opção dos períodos a lista com os voos são atualizadas para que fique visíveis os voos disponíveis para aquele determinado período.

![](https://raw.githubusercontent.com/wiki/DSW12018/fluge/images/Observer.png)
