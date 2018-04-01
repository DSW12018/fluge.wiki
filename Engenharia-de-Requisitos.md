### Histórico de Revisões

| Data      | Versão | Descrição     | Autor   |
|:---------:|:------:|:-------------:|:-------:|
|30/03/2018 |  1.0   | | Igor Gabriel|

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
<p align="justify"></p>