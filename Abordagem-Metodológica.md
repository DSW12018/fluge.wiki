| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 04/04/2018 | 0.1 | Adicionando Scrum e RUP | Igor Gabriel |
| 05/04/2018 | 0.2 | Adicionando XP e Kanban | Igor Gabriel |

### 1. Introdução
Este documento tem o intuito de expor de forma clara, como a equipe de desenvolvimento selecionou as abordagens que serão utilizadas durante a disciplina, destacando-se os principais recursos que serão absorvidos de cada uma delas. Deste modo, a metodologia  seguida será uma metodologia híbrida, com características ágeis, tradicional e de processo. 

### 2. Scrum
O Scrum é uma metodologia ágil para gestão e planejamento de projetos de software. Que busca entregar resultados de maneira mais rápida e com menor custo, focando em produtos e serviços que se alinhem a necessidade do cliente.

#### 2.1. Recursos Incorporados
* Product Backlog: é uma lista contendo todas as funcionalidades desejadas para um produto.

* Sprint:  A Sprint representa um Time Box dentro do qual um conjunto de atividades deve ser executado. 

* Sprint Backlog: O Sprint Backlog é uma lista de tarefas que o Scrum Team se compromete a fazer em um Sprint. Os itens do Sprint Backlog são extraídos do Product Backlog, pela equipe, com base nas prioridades definidas.

* Scrum Master: O Scrum Master procura assegurar que a equipe respeite e siga os valores e as práticas do Scrum.

* Scrum Team: é a equipe de desenvolvimento.

* Sprint Retrospective: O Sprint Retrospective ocorre ao final de um Sprint e serve para identificar o que funcionou bem, o que pode ser melhorado e que ações serão tomadas para melhorar.

* Scrum Review Meeting: Ao final de cada Sprint é feito um Sprint Review Meeting. Durante esta reunião, o Scrum Team mostra o que foi alcançado durante o Sprint. Tipicamente, isso tem o formato de um demo das novas funcionalidades.

### 3. Rational Unified Process (RUP)
É um processo proprietário de Engenharia de software criado pela Rational Software Corporation, adquirida pela IBM. O RUP usa a abordagem da orientação a objetos em sua concepção e é projetado e documentado utilizando a notação UML (Unified Modeling Language) para ilustrar os processos em ação. Utiliza técnicas e práticas aprovadas comercialmente. Além de ser Iterativo e incremental.
Seu principal objetivo é assegurar a produção de um produto de software dentro do prazo e orçamentos disponíveis. Sendo um Processo Unificado o RUP capta seis das melhores práticas do desenvolvimento de software de forma satisfatória (2003, Krutchten). Essas práticas são: [1] Desenvolver o software iterativamente, [2] Gerenciar os requisitos, [3] Usar arquitetura baseada em componentes, [4] Modelar software visualmente, [5] Verificar a qualidade do software, [6] Gerenciar as mudanças do software.

#### 3.1 Recursos Incorporados
* Documento de Arquitetura: O Documento de Arquitetura de Software fornece uma visão geral de arquitetura abrangente do sistema, usando diversas visões de arquitetura para descrever diferentes aspectos do sistema.

* Documento de Visão: Neste documento é definida a visão que os envolvidos têm do produto a ser desenvolvido, em termos das necessidades e características mais importantes. Por conter uma descrição dos requisitos centrais pretendidos, ela proporciona a base contratual para requisitos técnicos mais detalhados.

* Diagrama de Pacotes: É um diagrama definido pela UML, que descreve os pacotes ou pedaços do sistema divididos em agrupamentos lógicos mostrando as dependências entre eles. Este diagrama é muito utilizado para ilustrar a arquitetura de um sistema mostrando o agrupamento de suas classes.

* Diagrama de Classe: É um diagrama UML que busca representar e descrever a estrutura de um sistema, apresentando suas classes, atributos, operações e as relações entre os objetos.

### 4. Extreme Programming (XP)
O eXtreme Programming(XP) é uma metodologia ágil que engloba um conjunto de boas práticas que tem o objetivo melhorar a qualidade do software. O XP engloba quatro valores fundamentais, são eles: 
Simplicidade:é necessária desde a forma como se levanta requisitos até a codificação e os testes da solução desenvolvida ; 
Comunicação: é obrigatória para que não haja lacunas em processos e problemas entre equipe, cliente e fornecedor; 
Feedback: retorno concreto dos clientes e dos usuários o mais cedo possível mantém o projeto nos trilhos.
Coragem: é preciso coragem para manter os três primeiros valores sempre, além de se adaptar às mudanças, que são constantes, é fundamental.

Além desses quatro valores fundamentais existem mais 12 práticas que constituem o XP, sendo elas: [1] Planejamento, [2] Versões Pequenas, [3] Testes, [4] Refatoração, [5]Programação por Pares, [6] Propriedade Coletiva do código, [7] Integração Contínua, [8]Semana de 40 horas, [9] Clientes Presentes, [10] Projeto simples, [11] Padronizações e [12] Metáfora.

#### 4.1 Recursos Incorporados
* Integração Contínua (Continuous Integration) - O código é integrado constantemente, isso evita que se gaste muito tempo corrigindo possíveis erros.

* Programação em Pares (Pair Programming) - Dois programadores trabalham na mesma estação de trabalho com o objetivo de diminuir os erros e aumentar o nivelamento do time.

* Padronização - será usada um guia de estilo para a padronização do código 

* Refatoração - será constante para que haja melhoria na qualidade do software.

* Testes - qualquer funcionalidade será dada como concluída caso os testes deste código sejam feitos.

### 5. Kanban
O Kanban é uma estrutura popular usada para implementar o desenvolvimento ágil de software. Ele precisa de uma comunicação de capacidade em tempo real e transparência total de trabalho. Os itens de trabalho são representados visualmente em um quadro do kanban, permitindo que os membros da equipe vejam o estado de cada parte do trabalho a qualquer momento. 
Um quadro básico do Kanban tem um fluxo de trabalho de três etapas: "To Do", "In Progress" e "Done" (a fazer, em andamento e feito).  A principal finalidade de representar o trabalho como um cartão no quadro do Kanban é permitir que os membros da equipe acompanhem seu andamento por meio do fluxo de trabalho e de uma maneira altamente visual. Os cartões Kanban apresentam informações cruciais sobre determinado item de trabalho, dando visibilidade total à equipe sobre quem é o responsável por ele, uma breve descrição da tarefa sendo feita, qual a estimativa de tempo para essa parte do trabalho e assim por diante. 

#### 5.1 Recursos Incorporados
Será utilizado o quadro do kanban e seus cartões com as tarefas, o qual o próprio GitHub fornece essa ferramenta, através da extensão ZenHub, onde essas tarefas serão organizadas como as User Stories. O Kanban terá as seguintes colunas:

* To-do (Backlog): atividade a ser realizada;

* Doing (In Progress): atividade que está sendo realizada;

* Review: atribuído ao Scrum, que tem a tarefa de revisar o que foi feito, com o intuito de observar se está de acordo com os critérios que foram definidos;

* Done: foi revisado e aceito, já que atendeu a todos os critérios.


### 6. Referências
> Scrum. Disponível em http://www.desenvolvimentoagil.com.br/scrum/. Acesso em 04 de Abril de 2018 

> Artefatos RUP. Disponível em http://www.funpar.ufpr.br:8080/rup/process/artifact/ovu_arts.htm Acesso em 04 de Abril de 2018

> Kruchten, Phillippe. (2003), Introdução ao RUP: Rational Unified Process, Primeira Edição, Ciência Moderna.

> eXtreme Programming. Disponível em ftp://ftp.ufv.br/dpi/mestrado/XP/A%20-%20XP%20e%20Qualidade/Bonato,%20A%20-%20XP%20e%20Qualidade.pdf. Acesso em 05 de Abril de 2018 

> eXtreme Programming. Disponível em http://www.devmedia.com.br/extreme-programming-conceitos-e-praticas/1498. Acesso em 05 de Abril de 2018

> Kanban. Disponível em https://br.atlassian.com/agile/kanban Acesso em 05 de Abril de 2018

