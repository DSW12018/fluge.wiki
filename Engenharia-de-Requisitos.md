### Histórico de Revisões

| Data      | Versão | Descrição     | Autor   |
|:---------:|:------:|:-------------:|:-------:|
|30/03/2018 |  1.0   | Introdução e Gerenciamento de Requisitos | Igor Gabriel|
|01/04/2018 |  2.0   | Rastreabilidade e Elicitação de Requisitos | Igor Gabriel|

## 1. Introdução
<p align="justify">Com base no PMBOK 5ª edição, a engenharia de requisitos é definida como sendo a fase onde procura-se entender as necessidades dos stakeholders através de determinadas técnicas de elicitação [1]. Além disso, documenta-se todas as informações obtidas com a engenharia de requisitos com o intuito de alinhar todos os envolvidos com o projeto e eliminar possíveis ambiguidades que possam surgir, ou seja, esses documentos serão o guia durante todo o desenvolvimento do projeto/sistema. Para que o projeto obtenha sucesso é necessário gerenciar os requisitos para que todos possam ser atendidos e as partes interessadas ao final do projeto tenham alcançado o que se esperava.</p>

## 2. Gerenciamento de Requisitos
<p align="justify">Atualmente tem-se a convicção que mudanças em requisitos ao longo do processo de desenvolvimento de software fazem parte do processo. Entre os motivos para que ocorram alterações em requisitos encontram-se necessidades não identificadas inicialmente, alterações no contexto onde o sistema está inserido, correção de erros detectados por processos de qualidade ou mesmo novas perspectivas por parte dos interessados. Alterações em requisitos podem implicar em mudanças em artefatos de desenho, de código, casos de testes. Todas estas mudanças devem ser acompanhas, de forma a garantir que todos os artefatos afetados por uma alteração de requisitos sejam corrigidos. As atividades ligadas ao processo de acompanhamento de mudanças são denominadas gerenciamento de requisitos [2].</p>

<p align="justify">Deste modo, com o embasamento apresentado anteriormente, os requisitos deste projeto será estruturado da seguinte forma: <b><i>Epics</i></b> como os requisitos de mais alto nível, <b><i>Features</i></b> um nível abaixo e as <b><i>User Stories</b></i> como os requisitos de nível mais baixo - diretamente implementáveis - além dos Requisitos Não Funcionais (NFR) como os requisitos “não palpáveis” da aplicação, que serão chamados de Requisitos de Qualidade.</p>

### 2.1 _Epics_
<p align="justify">São definições que guiam a visão do portfólio do produto, sendo de maior generalização.</p>

### 2.2 _Features_
<p align="justify">As Features serão descritas utilizando a matriz de (Features and Benefits Matrix - FAB) proposta pelo SAFe:</p>

* Feature - Uma frase curta dando um nome e um contexto;
* Hipótese de benefício - O benefício mensurável proposto para o usuário final ou empresa;

| **Nome da Feature** | **Feature** | **Hipótese de Benefício** |
| --- | --- | --- |
| FExx[Nome Significativo] | [Frase curta dando o nome e um contexto] | [Benefício mensurável proposto para o usuário final ou empresa] |

### 2.3 _User Stories_
<p align="justify">As histórias são descrições curtas de uma pequena peça de funcionalidade desejada, escrita na linguagem do usuário. As histórias implementam pequenas fatias de funcionalidades do sistema dimensionadas para que possam ser completadas pela equipe ágil em uma única iteração (<i>Sprint</i>). Estas sendo escritas em voz de usuário, da seguinte forma:</p>

| **Nome da História** | **Eu, como...** | **desejo...** | **para...** |
| --- | --- | --- | --- |
| USxx[Atividade] | [Papel] | [Atividade] | [Valor de Negócio] |

## 3. Rastreabilidade
<p align="justify">Um aspecto importante do gerenciamento de requisitos é assegurar a rastreabilidade destes. A rastreabilidade pode ser definida com sendo a técnica usada para prover relacionamento entre requisitos, arquitetura e implementação final do sistema [3]. Deste modo, é possível acompanhar e descrever a vida de um requisito, em ambas as direções; pré-rastreabilidade documenta o contexto a partir do qual emergem os requisitos; pós-rastreabilidade vincula os requisitos ao desenho do sistema e sua implementação.</p>

[Imagem Da Rastreabilidade]

## 4. Elicitação de Requisitos
<p align="justify">Após um estudo inicial de viabilidade, o próximo estágio do processo de engenharia de requisitos é a elicitação requisitos. Nessa atividade, os engenheiros de software trabalham com clientes e usuários finais do sistema para obter informações sobre o domínio da aplicação, os serviços que o sistema deve oferecer, o desempenho do sistema, restrições de hardware e assim por diante [5].</p>

<p align="justify">A elicitação de requisitos e análise de requisitos podem ser vistas como um processo iterativo, com feedback contínuo de cada atividade para outras atividades. O ciclo do processo começa com a descoberta de requisitos e termina com sua documentação [5].</p>

<p align="justify">Deste modo, as técnicas de elicitação escolhidas para obter os requisitos serão o <i>Rich Picture, Brainstorm</i> e Questionário.</p>

### 4.1 _Rich Picture_
<p align="justify">O <i>Rich Picture</i> é uma maneira de explorar, reconhecer e definir uma situação e expressá-la por meio de diagramas para criar um modelo mental preliminar. o <i>Rich Picture</i> ajuda a abrir a discussão e chegar a uma compreensão ampla e compartilhada de uma situação.</p>

O resultado do Rich picture desenvolvido pela equipe pode ser encontrado [aqui].

### 4.2 _Brainstorm_
<p align="justify">O <i>Brainstorm</i> é uma técnica onde um grupo se reúne e utilize a diversidade de pensamentos e experiências para gerar soluções inovadoras, sugerindo qualquer pensamento ou ideia que vier à mente a respeito do tema tratado. Com isso, espera-se reunir o maior número possível de ideias, visões, propostas e possibilidades que levem a um denominador comum e eficaz para solucionar problemas e entraves que impedem um projeto de seguir adiante.</p>

O resultado do <i>Brainstorm</i> desenvolvido pela equipe pode ser encontrado no endereço: [https://docs.google.com/document/d/1CDOXN2m1HQeYC1K7hLIGeiSxwPQ-PyfWZigSP_q0S8Q/edit?usp=sharing](https://docs.google.com/document/d/1CDOXN2m1HQeYC1K7hLIGeiSxwPQ-PyfWZigSP_q0S8Q/edit?usp=sharing).

### 4.3 Questionário
<p align="justify">Para atender a tarefa de levantamento de requisitos foi realizado um questionário através da ferramenta Typeform que tinha como principal intuito validar alguns requisitos que foram levantados pela equipe e poder elicitar o máximo de informação dos participantes do questionário, possibilitando traçar um perfil para o futuro público alvo.</p>

O análise do questionário pode ser encontrado [aqui].

## 5. Referências

>[1] PMI. Um guia do conhecimento em gerenciamento de projetos. Guia PMBOK 5a. ed. - EUA: Project Management Institute, 2013.

>[2] http://www.dbd.puc-rio.br/depto_informatica/05_20_sayao.pdf

>[3] Edwards, M. & Howell, S., “A Methodology for System Requirements Specification and Traceability for Large Real-Time Complex Systems”, technical report, U.S. Naval Surface Warfare Center-Dahlgren Division, Dahlgren, Va., 1991.

>[4] Davis, A. M., “Software Requirements: Objects, Functions and States”. Englewood Cliffs, New Jersey: Prentice Hall, 1993

>[5] SOMMERVILLE, I., Engenharia de Software, 9ª Edição. São Paulo: Pearson Prentice Hall, 2011.