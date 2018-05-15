## Introdução

Padrões de projeto relacionados a Engenharia de Software são boas soluções que já foram aplicadas e mostraram ser eficiente. Essas soluções se consolidam por resolverem problemas recorrentes relacionados ao contexto do software, tanto no seu desenvolvimento quanto sua manutenção. Padrões são boas párticas que estão formalizadas, ou seja, há um modelo genérico de como resolver determinado problema. Os padrões de projetos GOF(Gang of Four) se constituem de 23 padrões, estes divididos em três subcategorias. As categorias são: criacional, estrutural e comportamental.

Este documento trata os padrões GoF que a equipe conseguiu identificar e foram implementados. Cada um está listado e possui sua especificação a seguir.

## Builder

O padrão builder é usado para criar objetos complexos com partes constituentes que precisam ser criados na mesma ordem ou usando um algoritmo específico. Uma classe externa controla o algoritmo de construção.

### Implementação

O padrão foi implementado na parte de criação de uma reserva de voo. A reserva é composta por diversos outros objetos tais como compra (Purchase), passageiro (Passenger),  voo (Flight). De forma a estrutura o processo de criação de uma reserva, o padrão builder foi identificado como o mais adequado para o problema.

O padrão não foi implementado em sua forma purista pois não foi criada uma classe diretor que recebe como parâmetro em seu construtor o FlightBookingBuilder. Nesse caso, a classe diretor é uma classe da api GraphQL responsável por receber os dados que compõem uma reserva de voo e assim gerá-lá através do builder.

O diagrama abaixo apresenta a solução implementada. A classe FlightBooking é detalhada no [[Diagrama de Classes]] da aplicação.


![](https://raw.githubusercontent.com/wiki/DSW12018/fluge/images/builder.png)

## Composite
A intenção do Padrão de projeto Composite é compor objetos em estruturas de árvore para representar hierarquia partes-todo, deste modo, permite aos clientes tratarem de maneira uniforme objetos individuais e composições de objetos.

#### Implementação
O composite foi amplamente utilizado na interface de usuário.

O padrão não foi implementado de forma purista. Apesar de haver essa possibilidade, ela seria desnecessária, pois a biblioteca a qual se estava utilizando para montar os composites permitia que a mesma operação fosse realizada de forma sintáticamente mais simplificada, utilizando os recursos da linguagem JavaScript.

O diagrama abaixo exemplifica um caso de implementação do composite na página de resultados de uma busca de voo.

![](https://raw.githubusercontent.com/wiki/DSW12018/fluge/images/composite.png)

A classe Componente é uma classe provida pelo React. A classe voo é o composite. Ela possui uma lista de leafs (FlightCard) que na prática são herdadas da classe Component.

Flights é o composite pois esta classe é responsável por decidir qual FlightCard será mostrado na interface de usuário.

Uma operação em comum à todas as classes é o método render, responsável por renderizar o HTML na ui.

## Decorator
A intenção do Padrão de projeto Decorator é agregar, dinamicamente, responsabilidades adicionais a objetos, ou seja, fornecer uma alternativa flexível ao uso de subclasses para extensão de funcionalidades.

#### Implementação
A utilização no projeto ocorreu através dos filtros de voos, onde foi necessário criar algumas condições para verificar o período do voo, ou seja, no nosso contexto era necessário mostrar, somente o(s) período(s) - manhã, tarde, noite - que o viajante, que está procurando voos, filtrou para busca.

O diagrama abaixo apresenta a implementação. A classe Component é provida pelo React. Filters é a classe que renderiza o checkboxes com opções de filtros de voos. FiltersContainer é o objeto "decorado". Este objeto possui o atributi "shiftFilter" (filtro de turno) e o método applyFilter que aplica um filtro de voos.

O padrão não foi implementado em sua forma purista devido as bibliotecas utilizadas, porém a implementação segue o mesmo princípio.

![](https://raw.githubusercontent.com/wiki/DSW12018/fluge/images/decorator.png)

## Facade

O facade é utilizado para definir uma interface simplificada para um subsistema mais complexo. Cada Facade é responsável por receber a requisição, porém, essa requisição é delegada a uma classe responsável para tratá-la.

### Implementação

O padrão facade foi implementado na API GrahQL, através da criação de uma Controller (API) que recebe todas as requisições. Não há problema de desempenho porque a aplicação tem poucas opções de operações a serem feitas e, além disso, o GraphQL opera em camadas. Onde a camada superior recebe a requisição e envia a uma camada inferior, de acordo com seu tipo. Existem dois tipos globais que são "query" e "mutation".

Query é responsável por realizar busca, sendo parametrizada ou não.

Mutation é responsável por gravar novos registros, alterações ou apagar registros.

O código abaixo é um exemplo de requisição. É uma requisição do tipo "query". A operação realizada é "flights". Os parâmetros são a origem (origem) e o destino (destination) do voo.

```

query {
    flights(
      origin: "BSB",
      destination: "CWB"
    ) {
      airline {
        iata,
        name
      },
      flight_number,
      departure,
      arrival,
      duration,
      origin {
        iata,
    	  name
      },
      destination {
        iata,
        name
      }
    }
  }

```

Após processada a requisição pela classe responsável, a aplicação retornará uma lista em JSON, tal como a mostrada abaixo.

```
{
  "data": {
    "flights": [
      {
        "airline": {
          "iata": "G3",
          "name": "GOL"
        },
        "flight_number": 1756,
        "departure": "09:55",
        "arrival": "11:32",
        "duration": "01:37",
        "origin": {
          "iata": "BSB",
          "name": "Aeroporto Internacional de Brasília"
        },
        "destination": {
          "iata": "CWB",
          "name": "Aeroporto Internacional Afonso Pena"
        }
      },
      {
        "airline": {
          "iata": "G3",
          "name": "GOL"
        },
        "flight_number": 1756,
        "departure": "09:55",
        "arrival": "11:32",
        "duration": "01:37",
        "origin": {
          "iata": "BSB",
          "name": "Aeroporto Internacional de Brasília"
        },
        "destination": {
          "iata": "CWB",
          "name": "Aeroporto Internacional Afonso Pena"
        }
      },
      {
        "airline": {
          "iata": "G3",
          "name": "GOL"
        },
        "flight_number": 1756,
        "departure": "09:55",
        "arrival": "11:32",
        "duration": "01:37",
        "origin": {
          "iata": "BSB",
          "name": "Aeroporto Internacional de Brasília"
        },
        "destination": {
          "iata": "CWB",
          "name": "Aeroporto Internacional Afonso Pena"
        }
      }
    ]
  }
}
```
## Observer
A intenção do Padrão de projeto Observer é definir uma dependência um para muitos entre objetos, de maneira que quando um objeto muda de estado todos os seus dependentes são notificados e atualizados automaticamente.

#### Implementação
Para a implementação do Filtro de voos, em que o viajante pode filtrar os voos de acordo com um determinado período do dia (manhã, tarde e noite), foi utilizado o padrão Observer, em que ao selecionar o check-box com a opção dos períodos a lista com os voos são atualizadas para que fique visíveis os voos disponíveis para aquele determinado período.

![](https://raw.githubusercontent.com/wiki/DSW12018/fluge/images/Observer.png)
