## Introdução
os padrões GRASP (_General Responsibility Assignment Software Patterns_) são formados por princípios/padrões que servem de base para a atribuição de responsabilidades em um projeto orientado a objetos. O conceito de responsabilidade deve ser compreendido, basicamente, como as obrigações que um objeto possui quando se leva em conta o seu papel dentro de um determinado contexto. Além disso, é preciso considerar ainda as prováveis colaborações (interações) entre diferentes objetos.

## Visão Geral

### Criador
O padrão criador faz a atribuição a uma classe a responsabilidade de criação de objetos de outra classe. 
Este padrão foi utilizado nas reservas de voos, onde a classe _FlightBookingBuilder_ é responsável por criar o objeto dependo do tipo reserva será feita no ato da compra de passagem.

### Alta Coesão
Trata-se do conceito onde uma classe deve fazer apenas o que faz sentido para ela.
A alta coesão no projeto foi garantida através da modularização em suas classes, garantindo assim que cada classe tem a responsabilidade única de comunicar os dados da sua entidade referente da aplicação para o banco de dados e vice-versa.

###  Baixo Acoplamento
O conceito de baixo acoplamento diz que uma classe deve depender o mínimo possível de outras classes, ou seja, cada classe é responsável por uma tarefa específica, não sobrecarregando com várias funcionalidades.
Durante o desenvolvimento de um sistema, ao se utilizar a arquitetura MVC é possível amenizar o acoplamento entre as camadas de modelo e de interface com o usuário, criando as classes controladoras que fazem uma interface entre essas duas camadas. Logo é possível enxergar o padrão GRASP de baixo acoplamento nas classes _controller_, que no Ruby, faz o intermédio entre as camadas model e view (que no caso desse projeto esse papel foi desempenhado pelo React, como front-end). 

### Polimorfismo
Polimorfismo é o princípio do qual as subclasses de uma hierarquia são capazes de invocar métodos com mesma assinatura mas com comportamentos diferentes. Atribuir responsabilidades as classes usando o polimorfismo é indicado quando o comportamento varia de acordo com as classes.

### Variações Protegidas
Com a arquitetura implementada no projeto é possível a separação de back-end, front-end e a camada de persistência (graphql), onde permite que exista um maior encapsulamento entre esses elementos, evitando que mudanças feitas em algum desses módulos cause um impacto pequeno nos outros módulos.