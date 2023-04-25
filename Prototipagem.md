## Nome/Propósito: 
PetFast - Disponibilizar uma lista de lojas que tem os produtos e/ou serviços desejados pelosconsumidores e facilitar a entrada de novas lojas “pet” no mercado.

## Business Case (Contexto onde o sistema está envolvido e como ele gera valor)
Em uma residência que possui pelo menos 1 pet, é comum os donos irem frequentemente ao PetShop ou procurarem o melhor estabelecimento para poder cuidar do seu pet. Porém, isso demanda tempo, pois mesmo após morar por certo período em uma região pode ser difícil encontrar lugares de confiança que oferecem um bom serviço e com um preço justo. O sistema de delivery voltado para pets vem para ajudar a solucionar esse problema, já que através do sistema pode-se escolher um estabelecimento sem sair de casa e sem ficar procurando lojas que vendem um certo tipo de produto para o seu pet. Dessa maneira, é só procurar o produto desejado e comprá-lo, trazendo assim mais economia e rapidez para o dia a dia.

## Processo de Negócio Principal (aquele onde o valor é gerado para o cliente)
Primeiro o cliente se cadastra de acordo com o seu objetivo, caso seja um usuário padrão entrará com seus dados pessoais, se for um estabelecimento serão necessários os dados do estabelecimento, sendo o CNPJ um identificador. Posteriormente, o usuário terá acesso à loja, onde será possível selecionar o(s) item(s) desejado(s) e, assim que escolhidos, ele será direcionado ao carrinho de compras, onde poderá definir o endereço de entrega e finalizar a compra. Caso seja um estabelecimento, será necessário informar ao sistema quais serão os produtos disponibilizados.

## Entidades
* Consumidor
* Estabelecimento
* Produto
* Carrinho
* Pedido

## Casos de Uso
* Manutenção do carrinho de compras (4 casos de uso - CRUD - Create, Read, Delete e Update)
* Manutenção do Produto (3 casos de uso - CRD - Create, Read e Delete)
* Manutenção do Pedido (3 casos de uso - CRD - Create, Read e Delete)
* Manutenção da Conta do Consumidor (4 casos de uso - CRUD - Create, Read, Delete e Update)
* Manutenção do da Conta do Estabelecimento (4 casos de uso - CRUD - Create, Read, Delete e Update)

Total: 18 casos de uso

## Telas a projetar em HTML
Login do cliente, cadastro do cliente, login do estabelecimento, cadastro do estabelecimento, página inicial do cliente, carrinho, perfil do cliente, página inicial do estabelecimento, perfil do estabelecimento, página de adicionar produtos do estabelecimento, página de visualizar produtos do estabelecimento. 11 telas onde ocorre o processo de negócio principal do sistema, levando oresultado para o usuário/cliente.

## Protótipo das telas do fluxo principal
[PetFast-Protótipo.pdf](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_6/files/11320492/PetFast-Prototipo.pdf)
