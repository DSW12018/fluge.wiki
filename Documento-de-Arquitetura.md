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
### 1.4. Referências
### 1.5. Visão Geral

## 2. Representação Arquitetural
### 2.1. Visão de Implementação
Descreve o mapeamento do software e mostra os aspectos distribuídos do sistema.  
**Artefatos:** Código, Plano de Gerenciamento de Software.

### 2.2. Visão de Integração
Descreve a integração do software com serviços externos.  
**Artefatos:** Código, Plano de Gerenciamento de Software.

### 2.3. Visão de Deployment
Descreve as etapas que compõem o processo para o deploy do software no ambiente de produção.  
**Artefatos:** Diagrama de Deployment.

### 2.4. Visão de Dados
Descreve os elementos persistentes significativos do ponto de vista da arquitetura.  
**Artefatos:** Diagrama de Classes, ERD.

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