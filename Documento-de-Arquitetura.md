## Histórico de Revisões

| Data       | Versão | Descrição                                                                                                                                                                                                            | Autor                                                   |
|------------|--------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------|
| 30/03/2018  | 0.1    | Abertura                                                                                                                                                                       | Kairon Velozo                                                |

## 1. Introdução
### 1.1. Objetivos
Este documento fornece uma visão geral da arquitetura abrangente do Flüge. Apresenta várias visualizações de arquitetura diferente para descrever os diferentes aspectos do sistema. Destina-se a transmitir aos interessados as decisões arquiteturais significativas que foram tomadas.

### 1.2. Escopo
Descrição da arquitetura do website de busca e compra de passagens aéreas online Flüge.

### 1.3. Abreviações, Acrônimos e Definições
| Acrônimo | Definição                         |
|----------|-----------------------------------|
| API      | Application programming interface |
| UI       | User Interface                    |
| NFR      | Non-Functional Requirements Framework       |
| UI       | User Interface                    |
### 1.4. Referências
### 1.5. Visão Geral

## 2. Representação Arquitetural
### 2.1. Implementação
#### 2.1.1 Back-end (API)
A API será desenvolvida utilizando a arquitetura MVC (_Model-View-Controller_), implementado através do _framework_ Ruby on Rails.

#### 2.1.2 Front-end (UI)
A interface de usuário está desenvolvida utilizando a arquitetura Flux, implementada através da biblioteca React, desenvolvida pela equipe do Facebook.

O Flux é uma arquitetura relativamente nova que introduz o conceito de fluxo de dados unidirecional.

Os artefatos utilizados para o desenvolvimento do front-end serão os diagramas NFR, protótipo e histórias de usuário.

### 2.2. Integração
A integração do back-end com o front-end será feita através de uma API GraphQL.

A utilização do GraphQL trás uma série de benefícios para o desenvolvimento do Fluge.
- Endpoint único responsável por processar as requisições de busca e mutação.
- Menor número de requisições a API, devido a possibilidade de especificação de necessidade de múltiplos recursos numa só requisição (_underfetching_).
- Busca específica de informações, evitando o retorno de dados desnecessários (_overfetching_).

### 2.3. Deployment
#### 2.3.1 Back-end (API)

#### 2.3.2 Front-end (UI)
### 2.4. Banco de Dados


## 3. Metas e Restrições Arquiteturais
### 3.1. Metas
A arquitetura do Fluge foi definida de forma a atender as seguintes metas:

**Desacoplamento** - A separação do software em duas frentes: interface de usuário (frontend) e API (backend), facilitará para a equipe de desenvolvimento a divisão de tarefas necessárias para a construção do software. Além disso, permite escolher as melhores soluções tecnológicas para a implementação de cada frente, levando em consideração quesitos de boas práticas de software e _know-how_ da equipe.

**Deployment** - Oferecer maior flexibilidade para definição das fases necessárias para a implantação do software nos ambientes de produção, utilizando as ferramentas e serviços mais adequados para cada frente do sistema, levando em consideração tanto a otimização de custos, tal como requisitos técnicos.

**Evolução** - A necessidade do desenvolvimento de novas funcionalidades poderá ser feita de forma independente na API e na interface de usuário, inclusive, adotando outras tecnologias, desde que a integração entre as duas frentes seja mantida.

### 3.2. Restrições

A escolha arquitetural também levou a identificação de algumas restrições:

**Expertise** - A equipe não possui muito experiência de desenvolvimento nas tecnologias escolhidas. Entretanto, sabendo de tal restrição, buscou-se elaborar um [[Plano de Gerenciamento de Riscos]] para que o projeto possa ser desenvolvido com êxito.

**Padrões de Projeto** - Apesar de o software adotar padrões de projeto bem conhecidos no mercado, pode encontrar-se dificuldade para adoção de padrões de projetos requeridos para a avaliação do projeto.

## (?). Qualidade
Pela natureza do produto, foram definidos os seguintes requisitos de qualidade do Flüge:
* Escalabilidade
* Disponibilidade
* Usabilidade
* Segurança

Os meios e decisões realizadas para atender de maneira satisfatória tais requisitos estão descridos no documento NFR.