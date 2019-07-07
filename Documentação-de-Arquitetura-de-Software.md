# iGás2O - DAS
### Versão 1.0

### Histórico de Revisão

Data         |Versão        |Descrição | Autor
-------------|--------------|----------|-------
06/07/2019   |1.0           |Documento Inicial| Naamã Lima

### 1. Introdução
Este documento apresenta a arquitetura proposta para desenvolvimento do aplicativo mobile iGás2O. A arquitetura é apresentada através de um conjunto de visões que juntas visam cobrir os principais aspectos técnicos relativos ao desenvolvimento e implantação do sistema em questão. O objetivo é capturar e comunicar as principais decisões tomadas com relação à arquitetura do sistema. 

**1.1 Objetivo**

Este documento tem como objetivo apresentar uma arquitetura para aplicativo que possui característica de compra e venda.

**1.2 Escopo**

Este documento trata da implementação do sistema iGás2O com base nos Requisitos Funcionais e diagrama de casos de uso.

O usuário pode solicitar gás ou água através do aplicativo, onde internamente o pedido será direcionado para o depósito parceiro mais próximo da localidade. O cliente pode acompanhar a rota para entrega do pedido, pagar online e receber notificações.	

Uma interface web servirá como modulo administrativo para emissão de relatórios e gerenciamento de fornecedores.				

**1.3 Referências**

**1.4 Visão Geral**

Esse documento está dividido nas seguintes seções:

Introdução
Representação da Arquitetura
Restrição de Arquitetura
Visão de Casos de Uso
Visão de Implementação
Tamanho e Desempenho
Qualidade

### 2. Representação da Arquitetura

![Arquitetura do Sistema](https://i.ibb.co/gFF0cbC/arq2.jpg)
Como mostra a ilustração acima, a arquitetura segue um modelo tradicional onde existe uma comunicação entre as Aplicações e uma API Rest, e outra comunicação entre a API e Banco de Dados.

### 3. Restrições de Arquitetura

A construção da interface das aplicações Mobile e Web devem ser desenvolvidas com o framework Angular, que permite criar o front-end com uma qualidade e produtividade surpreendente!

A API deve ser desenvolvida com o framework PHP Laravel, já que ele usa arquitetura MVC deixando o código limpo e ajuda a desenvolver aplicações seguras e robustas de forma ágil e eficiente.

Para a persistência de dados será utilizado o PostgreSQL.

### 4. Visão de Casos de Uso
![Caso de uso principal](https://i.ibb.co/JnMBxWy/casos-de-uso-i-G-s2-O-1.jpg)
Os diagramas elaborados representam de forma abstrata os requisitos funcionais do sistema. As Figura acima apresenta o diagrama de caso de uso do sistema com os atores Cliente e Sistema, os quais por meio de desenhos simples, descrevem de maneira bem objetiva as funcionalidades do sistema e as interações dos usuários com elas.

**Protótipos**
![Prototipo_1](https://i.ibb.co/sRnpQPP/Slide3.jpg)
![Prototipo_2](https://i.ibb.co/fMMtBVG/Slide4.jpg)
![Prototipo_3](https://i.ibb.co/BTP9W6x/Slide5.jpg)
![Prototipo_4](https://i.ibb.co/RTSm9H3/Slide6.jpg)

### 5. Visão de Implementação

### 6. Tamanho e Desempenho

### 7. Qualidade


