**Histórico de Revisão**

| **Data** | **Versão** | **Descrição** | **Autor(es)** |
| --- | --- | --- | --- |
| 03/04/2018 | 1.0 | Introdução | Thiago Ribeiro |
| 04/04/2018 | 2.0 | Posicionamento | Thiago Ribeiro |
| 05/04/2018 | 3.0 | Descrição do usuário | Thiago Ribeiro |
| 06/04/2018 | 4.0 | Envolvidos | Igor Gabriel, Thiago Ribeiro |
| 06/04/2018 | 5.0 | Visão geral do produto | Thiago Ribeiro |


# Índice
[1. Introdução](#1-introdução)  
&nbsp;&nbsp;[1.1. Objetivos](#11-objetivos)  
&nbsp;&nbsp;[1.2. Escopo](#12-escopo)  
&nbsp;&nbsp;[1.3. Visão geral do documento](#13-visão-geral-do-documento)  
&nbsp;&nbsp;[1.4. Referências](#15-referências)  
[2. Posicionamento](#2-posicionamento)  
&nbsp;&nbsp;[2.1. Oportunidade de Negócios](#21-oportunidade-de-negócios)  
&nbsp;&nbsp;[2.2. Descrição do problema](#22-descrição-do-problema)  
&nbsp;&nbsp;[2.3. Sentença de Posição do Produto](#23-sentença-de-posição-do-produto)  
[3. Descrição do usuário](#3-descrição-do-usuário)  
&nbsp;&nbsp;[3.1. Usuário](#31-usuário)  
&nbsp;&nbsp;[3.2. Principais necessidades do usuário](#32-principais-necessidades-do-usuário)  
&nbsp;&nbsp;[3.3. Ambiente do usuário](#33-ambiente-do-usuário)  
&nbsp;&nbsp;[3.4. Alternativas e competição](#34-alternativas-e-competição)  
[4. Envolvidos](#4-envolvidos)  
[5. Visão geral do produto](#5-visão-geral-do-produto)  
&nbsp;&nbsp;[5.1. Perspectiva do produto](#51-perspectiva-do-produto)  
&nbsp;&nbsp;[5.2. Recursos do produto](#52-recursos-do-produto)  

# **1. Introdução**

  ### **1.1. Objetivos**

<p align = "justify"> O objetivo deste documento é explicar e esclarecer a respeito do escopo do projeto, auxiliando os desenvolvedores e leitores a entender a proposta do produto e também é objetivo deste documento introduzir o posicionamento do software frente ao problema a se solucionar, aos seus usuário e ao mercado em que se encontra.</p>

  ### **1.2. Escopo**

<p align = "justify">Podemos encontrar atualmente diversas linhas aéreas que oferecem serviços de viagens. Diante de tamanha variedade em ofertas nas quais o usuário muitas vezes deseja economizar ou encontrar ofertas diferentes nas quais o satisfaça, o Fluge busca possibilitar a exibição das melhores ofertas para o usuário, concedendo-o praticidade, agilidade e a guiá-lo a sua melhor escolha. <p>

  ### **1.3. Visão Geral do Documento**

<p align = "justify"> Este documento contém detalhes a respeito das características do sistema a ser desenvolvido, esclarecendo os problemas que se busca mitigar e como as soluções propostas atendem a esses requisitos.
A organização deste documento se dá da seguinte maneira: inicialmente estão esclarecidas as razões que influenciaram o desenvolvimento da aplicação, assim como a descrição dos envolvidos. E por fim são descritos os recursos do produto e suas funcionalidades.
 <p>

  ### **1.4. Referências**

Momondo em &lt;https://www.momondo.com.br&gt;. Acesso em: 03/04/2018

# **2. Posicionamento**

  ### **2.1. Oportunidade de Negócios**

<p align = "justify">A busca por viagens e em especial a busca pela melhor oferta que atenda satisfatoriamente às exigências do consumidor é demasiadamente grande, seja ela de qualidade, preço, serviço, horário ou praticidade.  No desejo do consumidor ser satisfeito ele muitas vezes é submetido a buscar ofertas de uma maneira desenfreada, de tal forma que tem de visitar diversos sites de linhas aéreas a fim de encontrar a oferta que mais se enquadre a sua necessidade. Diante desse cenário, o Fluge visa ser um auxiliador para conectar o consumidor para a sua oferta desejada , possibilitando encontrá-la com mais agilidade
 <p>

  ### **2.2. Descrição do problema**

| **O problema seria** | Encontrar passagens aéreas que satisfaça o usuário diante de uma grande variedade de ofertas|
| --- | --- |
| **que afeta** | as pessoas que procuram por passagens aéreas e as linhas aéreas|
| **cujo impacto é** | perda de tempo ou a passagem mais adequada para o usuário não ter sido encontrada e   consequentemente algumas passagens não serem vendidas |
| **e uma boa solução seria** | uma plataforma que permita e auxilia a busca da oferta da passagem aérea que mais se enquadre em sua necessidade ou desejo no momento|

  ### **2.3. Sentença de Posição do Produto**

| **Para** | as pessoas que procuram por passagens aéreas|
| --- | --- |
| **que** | estão interessadas em encontrar a passagem mais adequada para sua necessidade|
| **o Fluge** | é uma plataforma Web |
| **que** | disponibiliza ofertas de passagens aéreas |
| **diferente de** | plataformas web de empresas de linhas aéreas que monopolizam suas ofertas|
| **nosso produto** | oferece uma maneira de expor ao usuário as melhores ofertas possíveis diante de uma variedade de ofertas de diferentes linhas aéreas |

# **3. Descrição do Usuário**

  ### **3.1. Usuário**

| **Nome** | **Descrição** | **Responsabilidades** |
| --- | --- | --- |
| Cliente | Pessoa interessada em adquirir alguma passagem aérea| Utilizar os métodos de buscar oferecidos pelo Fluge para a viajem desejada|

  ### **3.2. Principais necessidades do usuário**

| **Necessidade** | **Problema** | **Solução Proposta** | **Solução Atual** |
| --- | --- | --- | --- |
| O cliente tem a necessidade de encontrar uma passagem aérea desejada | A dificuldade de encontrar uma passagem aérea que atenda os requisitos do cliente de maneira prática| Um sistema web no qual auxilie o cliente em encontrar a partir de um sistema de busca uma passagem aérea que satisfaça os requisitos do cliente| O cliente pode fazer uma busca manual no qual percorre vários sites de linhas aéreas ou ultilizar um outro site que ofereçe serviços de busca de passagens aéreas |

  ### **3.3. Ambiente do usuário**

<p align = "justify">
A plataforma deve ser acessada a partir de um dispositivo conectado a internet, utilizando um navegador. A experiência do usuário deve ser semelhante em qualquer que seja o dispositivo, entretanto pode sofrer impacto pela velocidade da internet.
 <p>

### **3.4. Alternativas e competição**
    
  #### **3.4.1. Momondo**

<p align = "justify"> A momondo é um metabuscador de viagem que encontra e compara ofertas de voos, hotéis, aluguel de carros e pacotes de viagem. È um serviço gratuito, ou seja, nunca é adicionado taxas de reserva ou é usado cookies para inflacionar os preços.</p>

![](https://raw.githubusercontent.com/wiki/DSW12018/fluge/images/momondo.png)


# **4. Envolvidos**

| **NOME** | **DESCRIÇÃO** | **PRINCIPAIS RESPONSABILIDADES** |
| --- | --- | --- |
| Breno Mariz | Membro da equipe de desenvolvimento. | Executar o projeto, além de desenvolver e manter a documentação e o software. |
| Gustavo Braz | Membro da equipe de desenvolvimento. | Executar o projeto, além de desenvolver e manter a documentação e o software. |
| Igor Gabriel | Membro da equipe de desenvolvimento. | Executar o projeto, além de desenvolver e manter a documentação e o software. |
| Indiara Duarte | Membro da equipe de desenvolvimento. | Executar o projeto, além de desenvolver e manter a documentação e o software. |
| Kairon Velozo | Membro da equipe de desenvolvimento. | Executar o projeto, além de desenvolver e manter a documentação e o software. |
| Thiago Ribeiro | Membro da equipe de desenvolvimento. | Executar o projeto, além de desenvolver e manter a documentação e o software. |
| Vinicius Rodrigues | Membro da equipe de desenvolvimento. | Executar o projeto, além de desenvolver e manter a documentação e o software. |
| Weyler Almeida | Membro da equipe de desenvolvimento. | Executar o projeto, além de desenvolver e manter a documentação e o software. |
| Profª. Milene Serrano | Orientadora e Avaliadora do Projeto e Produto. | Acompanhar, avaliar e orientar o desenvolvimento do projeto. |


# **5. Visão geral do produto**

  ### **5.1. Perspectiva do produto**

  <p align = "justify">O produto tem como objetivo proporcionar uma maneira simples e prática do usuário que busca por passagens aéreas, possibilitando uma forma mais confortável de busca-las e compra-las. O produto tem como objetivo também auxiliar o usuário a partir de um modelo de busca que o guie para as melhores ofertas.</p>

  ### **5.2. Recursos do produto**

* <p align = "justify">Buscar Voos: Possibilita que o usuário busque voos apenas incluindo informações de origem e destino, data de partida e data de chegada.</p>
* <p align = "justify">Exibir categorias de preço: Essa funcionalidade permite que o usuário veja as categorias de preço após a realização de busca para possuir mais opções de escolha avaliando os preços das passagens.</p>
* <p align = "justify">Sugestões de Destinos: Este recurso possibilita que o usuário contemple diversos destinos sugeridos pela plataforma no qual o mesmo poderá especular ir em novos lugares que lhe agrade.</p>
