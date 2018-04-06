# Gerenciamento de Riscos
O processo de gerenciamento de riscos é uma das atividades mais significativas dentro da gerência de projetos, já que este envolve antecipar riscos que possam afetar o cronograma ou a qualidade do software que está sendo desenvolvido, assim como agir e tomar medidas que possam evitar ou diminuir esses riscos.

É possível visualizar os principais riscos identificados pela equipe dentro do projeto desenvolvido na disciplina ao se observar a tabela abaixo.

Risco|Afeta|Descrição
-----|-----|---------
Saída de algum membro da equipe|Projeto|Por quaisquer que sejam os motivos, a saída de ao menos um membro poderia comprometer a entrega do projeto.|
Membros cursando outras disciplinas|Projeto|Integrantes também tem que dedicar parte do seu tempo a realizar atividades de outras disciplinas.|
Descumprimento de prazos|Projeto e produto|Devido ao tamanho da equipe e dificuldades de comunicação, as entregas podem sofrer atrasos nas sprints.|
Escopo do produto subestimado|Produto|O escopo delimitado do produto de software pode estar sendo subestimado pelos integrantes.|
Adoção de tecnologias não familiares a todos da equipe|Produto|Devido a ausência de domínio da tecnologia por alguns membros da equipe, o desenvolvimento do produto pode ser prejudicada.|
Dependência de dados externos de voos|Projeto e produto|A API que irá fornecer os dados de consumo para aplicação pode ser descontinuada.|  

Este processo é iterativo e segue ao longo do projeto, possuindo quatro estágios bem definidos, são eles:
1. Identificação de Riscos
2. Análise de Riscos
3. Planejamento de Riscos
4. Monitoramento de Riscos

## Identificação de Riscos
É o primeiro estágio do processo de gerenciamento de riscos, onde são identificados os principais riscos que podem representar grandes ameaças, sejam elas para o processo e/ou para o produto final.

A seguir são relatados os principais riscos identificados separados por alguns dos tipos de riscos existentes.

Tipo de risco|Possíveis riscos
------------|----------------
Tecnologia|(1)Alguns membros da equipe ainda não possuem familiaridade com a tecnologia escolhida (Ruby on Rails e React).|
Pessoas|(2)Integrantes também tem que dedicar parte do seu tempo a realizar atividades de outras disciplinas.|
Organizacional|(3)Dificuldade em gerenciar o grande número de integrantes da equipe./ (4)O tempo disponível até a entrega do produto é bastante limitado.|
Estimativa|(5)O tempo de desenvolvimento do software pode estar sendo subestimado pelos integrantes./ (6)Devido a ausência de domínio da tecnologia por parte da equipe, a noção da complexidade do software a ser desenvolvido é vaga.|


## Análise de Riscos
Durante o processo de análise de riscos é realizada a avaliação da probabilidade de ocorrência dos riscos identificados e da gravidade que estes podem ter sobre o projeto e o produto final caso cheguem a ocorrer.

Na tabela abaixo são encontrados os riscos identificados para o projeto junto de suas respectivas probabilidades e efeitos.

Risco|Probabilidade|Efeito|
-----|-------------|------
(1)Falta de domínio da equipe com a tecnologia escolhida (Ruby on Rails e React).|Alta|Grave|
(6)Devido a ausência de domínio da tecnologia por parte da equipe, a noção da complexidade do software a ser desenvolvido é vaga.|Moderada|Grave|
(3)Dificuldade em gerenciar o grande número de integrantes da equipe.|Alta|Grave|
(4)O tempo disponível até a entrega do produto é bastante limitado.|Alta|Grave|
(2)Integrantes também tem que dedicar parte do seu tempo a realizar atividades de outras disciplinas.|Moderada|Tolerável|
(5)O tempo de desenvolvimento do software pode estar sendo subestimado pelos integrantes.|Moderada|Tolerável|

## Planejamento de Riscos
O processo de planejamento de riscos busca desenvolver estratégias para minimizar ou evitar os riscos que foram identificados. 

Logo abaixo podem ser encontrados os riscos seguidos de respectivas medidas tomadas pela equipe com o intuito de amenizar as chances destes ocorrerem.

Risco|Estratégia|
-----|----------
Saída de algum membro da equipe|Buscar manter comunicação contínua com os membros para não haver desmotivação.|
Número alto de integrantes|Acompanhamento de atividades realizadas por meio de KanBan (Trello) com o intuito de acompanhar o progresso dos membros da equipe, assim como suas dificuldades em concluí-las.|
Ausência de domínio da tecnologia|Estudo individual por parte dos integrantes e coletivo através da realização de treinamentos(Dojo) em conjunto com a realização de pareamentos.|
Membros cursando outras disciplinas|Utilização de planilha e disponibilidade e de preenchimento de tabela de horas, de forma que os membros sejam forçados a organizar melhor o seu tempo para que não haja conflito entre atividades das disciplinas.|
Descumprimento de prazos|Definir um cronograma de atividades levando em consideração as datas de pontos de controle e utilização de KanBan|
Espaço de tempo curto para desenvolvimento|Planejamento da Sprint proposto pela metodologia Scrum, de maneira que será proposto em formas de Estórias de Usuário o que deverá ser desenvolvido pela equipe em um time-box definido.|
Escopo do produto subestimado|Analisar viabilidade do projeto e compreender as reais necessidades do público alvo|
Adoção de tecnologias não familiares a todos da equipe|Desenvolver um plano de treinamento para os membros.|
Dependência de dados externos de voos|Elicitar mais fontes de dados para minimizar o risco de uma eventual     descontinuidade.

## Monitoramento de Riscos
O monitoramento de riscos consiste no acompanhamento dos riscos identificados inicialmente, ao longo de todo o processo, buscando verificar se a probabilidade dos riscos aumentou ou não e se os efeitos destes riscos mudou ou não.

Ao decorrer do desenvolvimento do projeto, os riscos presentes neste documento serão reavaliados e a partir de mudanças encontradas nas probabilidades e nos efeitos dos riscos identificados, serão tomadas novas medidas com a finalidade de evitar ou diminuir ao máximo as ameaças ao projeto e ao produto final.
