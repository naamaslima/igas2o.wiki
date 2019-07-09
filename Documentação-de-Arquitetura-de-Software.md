# iGás2O - DAS
### Versão 1.0

### Histórico de Revisão

Data         |Versão        |Descrição | Autores
-------------|--------------|----------|-------
06/07/2019   |1.0           |Documento Inicial| Naamã Lima, Augusto Félix, Raul Louiz, Ricardo Rivelino

### 1. Introdução
Este documento apresenta a arquitetura proposta para desenvolvimento do aplicativo mobile e sistema Web iGás2O. A arquitetura é apresentada através de um conjunto de visões que juntas visam cobrir os principais aspectos técnicos relativos ao desenvolvimento e implantação do sistema em questão. O objetivo é capturar e comunicar as principais decisões tomadas com relação à arquitetura do sistema. 

**1.1 Objetivo**

Este documento tem como objetivo apresentar uma arquitetura para aplicativo que possui característica de compra e venda.

**1.2 Escopo**

Este documento trata da implementação do sistema iGás2O com base nos Requisitos Funcionais e diagrama de casos de uso.

***1.2.1 Módulo Mobile***

O usuário pode solicitar gás ou água através do aplicativo, onde internamente o pedido será direcionado para o depósito parceiro mais próximo da localidade. O cliente pode acompanhar a rota para entrega do pedido, pagar online e receber notificações.	

***1.2.2 Módulo Web***

Este módulo contém implementações de especificações administrativas para emissão de relatórios e gerenciamento de fornecedores que facilitem tratamento de sessões de usuário e suas requisições.				

**1.3 Visão Geral**

Esse documento está dividido nas seguintes seções:

* Introdução
* Representação da Arquitetura
* Restrição de Arquitetura
* Visão de Casos de Uso
* Visão de Implementação

### 2. Representação da Arquitetura

![Arquitetura do Sistema](https://i.ibb.co/gFF0cbC/arq2.jpg)
Como mostra a ilustração acima, a arquitetura segue um modelo tradicional onde existe uma comunicação entre as Aplicações e uma API Rest, e outra comunicação entre a API e Banco de Dados.

### 3. Restrições de Arquitetura

Existem algumas restrições de requisito e de sistema principais que têm uma relação significativa com a arquitetura.

* A construção do aplicativo mobile deve ser desenvolvida com o framework Ionic, que permite criar aplicações multiplataforma. 

* A interface da aplicação web será construída com Angular, já que o Ionic utiliza o mesmo para criação da interface do aplicativo. 

* A API deve ser desenvolvida com o framework PHP Laravel, já que ele usa arquitetura MVC deixando o código limpo e ajuda a desenvolver aplicações seguras e robustas de forma ágil e eficiente.

* Para a persistência de dados será utilizado o PostgreSQL.

### 4. Visão de Casos de Uso
![Caso de uso principal](https://i.ibb.co/JnMBxWy/casos-de-uso-i-G-s2-O-1.jpg)
Os diagramas elaborados representam de forma abstrata os requisitos funcionais do sistema. As Figura acima apresenta o diagrama de caso de uso do sistema com os atores Cliente e Sistema, os quais por meio de desenhos simples, descrevem de maneira bem objetiva as funcionalidades do sistema e as interações dos usuários com elas.

**Protótipo**

É possivel observar o protótipo visual que foi criado para identificar as necessidades de interface e interação com o aplicativo. Tem como objetivo representar as funcionalidades do sistema de forma geral.

![Prototipo_1](https://i.ibb.co/sRnpQPP/Slide3.jpg)
![Prototipo_2](https://i.ibb.co/fMMtBVG/Slide4.jpg)
![Prototipo_3](https://i.ibb.co/BTP9W6x/Slide5.jpg)
![Prototipo_4](https://i.ibb.co/RTSm9H3/Slide6.jpg)

### 5. Visão de Implementação
![Implantação](https://i.ibb.co/HFsQKGS/Diagrama-implanta-o.jpg)

A arquitetura envolve os aplicativos disponibilizados nas plataformas Android, iOS e Navegadores WEB, além do servidor de aplicações e um banco de dados para armazenamento das informações.

Para a implantação da API e Banco de dados, pode-se utilizar um servidor com CPanel, este é bem simples e fácil de utilizar.


