## Introdução
Este documento apresenta todas as versões do diagrama de classes do Fluge. Além disso, é mostrada a descrição da organização utilizada para a elaboração do diagrama, de acordo com as tecnologias selecionadas para o desenvolvimento do Fluge.

## Organização

As classes em amarelo são todas herdadas da classe abstrata _ApplicationRecord_. Optou-se por não colocar tais heranças no diagrama para evitar poluí-lo, dificultando seu entendimento.

As classes em azul representam enumeradores. Apesar de no Ruby on Rails não haver necessidade que tais tipos de dados seja representados como classes, optou-se por colocá-los desta forma no diagrama para auxiliar a equipe de desenvolvimento na visualização destes pontos importantes.

O diagrama ainda não apresenta nenhum método pois ainda não levantou-se a necessidade dos métodos necessários. Porém, em caso de necessidade de métodos disponíveis, os desenvolvedores têm à disposição a documentação do Ruby on Rails e, mais especificamente, a API do ActiveRecord, implementado no projeto através da classe abstrata __ApplicationRecord_ [[http://api.rubyonrails.org/classes/ActiveRecord/Base.html]].

## Diagramas de Classe
### Versão 1.1
![Diagrama de Classes Versão 1.1](images/class-diagram-v-1.1.png)  
[ampliar](images/class-diagram-v.1.0.png)  

* **Autor(a)** - Kairon Velozo
* **Data** - 04/04/2018
* **Observações** - Corrigidos relacionamentos de diversas classes.

### Versão 1.0
![Diagrama de Classes Versão 1.0](images/class-diagram-v-1.0.jpg)  
[ampliar](images/class-diagram-v.1.0.jpg)  

* **Autor(a)** - Kairon Velozo
* **Data** - 31/03/2018
* **Observações** - Versão inicial do diagrama de classes.
