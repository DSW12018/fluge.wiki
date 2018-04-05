### 1.BrainStorm

<p align = "justify">O <i>Brainstorming</i> é técnica de dinâmica em grupo que é usada para resolver problemas específicos, para desenvolver novas ideias ou projetos, para juntar informação e para estimular o pensamento criativo.

#### 1.1. Primeira versão do Brainstorm

![](https://raw.githubusercontent.com/wiki/DSW12018/fluge/images/Brainstorm.jpg)

[Imagem Ampliada](https://raw.githubusercontent.com/wiki/DSW12018/fluge/images/Brainstorm.jpg)
 
#### 1.2. GIF

![](https://raw.githubusercontent.com/wiki/DSW12018/fluge/images/Brainstorm-animated.gif)

### 2. Ideias Geradas


Desenvolvimento de um site que ofereça funcionalidades de buscar e comprar passagens aéreas.

**Para buscar passagens o visitante precisa das seguintes informações:**
* Aeroporto de origem (nome da cidade ou código)
* Aeroporto de destino (nome da cidade ou código)
* Data de partida
* Data de volta (opcional)
* Adultos
* Crianças (padrão: 0)
* Não sei minhas datas ou o aeroporto de destino

**Após a busca, a página de voo pode ter:**
* Companhia aérea
* Número do Voo
* Data do voo (dia)
* Horário de partida e chegada
* Preços (modalidades de preços)
  * Opção mais barata ou mais cara (listar)
* Aeronave
* Duração do Voo
* Filtro dos voos:
  * Companhia aérea
  * Horário (manhã, tarde, noite)
  * Escalas, Voo Direto (talvez)
* Ordenação dos voos
  * Horário de partida
  * Horário de chegada
  * Preço
  * Duração
  * Escala
  * Companhia aérea

**Depois de escolher os voos de partida e chegada (se houver):**
* Mostrar voos selecionados com os preços e taxas aplicáveis
* Mostrar um botão de comprar
* Redirecionar para preencher dados dos passageiros

Cliente é diferente de passageiro, por isso precisamos de menos informações do cliente.

**Cada passageiro deve ter:**
* Nome
* Sobrenome
* Data de Nascimento
* Gênero
* Tratamento (suffix - sr., sra., etc)
* Tipo de Documento (CPF, RG, Passaporte)
* Número do Documento
* Atendimento Especial (descrição das necessidades do passageiro)

**Formas de pagamento**
* Boleto
  * Opção de imprimir o boleto
* Cartão de Crédito
  * Mostra as opções de parcelamento
  * Formulário para preenchimento dos dados do cartão
* Bitcoin
  * Mostrar o número da carteira de quem vai receber o pagamento
* QR Code (PicPay, Zapay) - Apps de Bancos
  * Gerar um QrCode para o pagamento

Após o pagamento o cliente poderá receber os dados das passagens por e-mail. Ele também poderá consultá-las no site.

**Para se cadastrar o cliente precisa das seguintes informações:**
* Nome completo
* Email
* Telefone (opcional)
* Senha
* Também pode se cadastrar com Facebook ou Google
