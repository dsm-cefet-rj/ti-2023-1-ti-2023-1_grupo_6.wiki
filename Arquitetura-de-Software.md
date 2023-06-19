# Arquitetura
## Documentação as is

### Introdução 
O estilo arquitetural adotado no projeto Pet Fast é baseado em camadas, distribuindo recursos através da utilização do estilo cliente-servidor. 
As camadas utilizadas são descritas em duas pastas: 
* [back](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_6/tree/main/back)
* [front](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_6/tree/main/front)

### Frontend
A estrutura geral de cada componente é uma pasta contendo o nome do componente, armazenando um arquivo index.js e um arquivo style.css. No entanto, uma pasta chamada estabelecimento dentro de componentes se apresenta como uma exceção a estrutura padrão vigente, contendo dois arquivos .js e dois arquivos .css.

#### Tabela e Diagrama

A tabela abaixo relaciona cada componente utilizado a sua respectiva responsabilidade: 
<html>
<body>
<!--StartFragment-->

Nome do Componente | Responsabilidade
-- | --
AddProducts | Componente para cadastro de produtos 
AddSection | Componente para incorporação de uma nova seção de produtos 
Birds | Componente utilizado para renderizar todos os produtos para pássaros 
Carrinho | Componente utilizado para retornar ao usuário o total a ser pago no carrinho, captar o endereço de entrega e realizar a finalização da compra 
Cats | Componente utilizado para renderizar todos os produtos para gatos 
CompraFinalizada | Componente que mostra tela de confirmação de compra efetuada com sucesso e encaminha para o acompanhamento dos pedidos 
consumerProfile | Componente que retorna informações de perfil do usuário. Além do mais, possibilita o deslogamento da conta e a exclusão da conta 
Dogs | Componente utilizado para renderizar todos os produtos para cachorros 
estabelecimento* | Componente utilizado para cadastro de estabelecimentos. Responsável pela renderização das informações do estabelecimento e dos produtos do estabelecimento 
Header | Componente utilizado para renderizar o cabeçalho da home do site, possibilitando a navegação para outras páginas 
HeaderLoja | Componente utilizado para renderizar o cabeçalho da tela da loja, possibilitando a navegação para outras páginas 
Home | Tela de início do site 
homeLoja | Tela de início da loja 
Login | Componente para realização do login no site como usuário 
LoginEstabelecimento | Componente para realização de login no site como estabelecimento 
Lojas | Componente utilizado para renderizar informações da loja 
menu | Componente responsivo utilizado para navegação para as telas de perfil, início e carrinho (mobile) 
navbar | Componente responsável pela navegação entre as seções de produtos 
OptionRegistration | Componente de seleção de registro de usuário ou registro de estabelecimento
pedidoEmAndamento | Componente que renderiza todos os pedidos vigentes, contendo detalhes de cada pedido 
pedidos | Componente que mostra o total do valor dos pedidos 
Rabbit | Componente utilizado para renderizar todos os produtos para coelhos 
storeOrders | Componente que renderiza todos os pedidos recebidos de alguma loja 
storeProfile | Componente que renderiza informações do perfil da loja, possibilitando o deslogamento do site e a exclusão da conta
UserRegistration | Componente responsável pelo registro dos usuários (não estabelecimento)  

<!--EndFragment-->
</body>
</html>

A imagem a seguir representa o diagrama de pacotes referente aos componentes da tabela:

![diagrama de pacotes](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_6/assets/95715418/8e8e17d8-33aa-40e8-bebf-5a40cc4588ee)

[Link](https://lucid.app/lucidchart/6016ee75-4e1b-46aa-a167-ca47a35a5381/edit?viewport_loc=-322%2C-553%2C3025%2C1199%2C0_0&invitationId=inv_85986e74-4c17-498e-9b6e-0c0f8653d25d)

### Backend
Para o backend, foi criado o componente app.js a fim de definir as rotas e integrar o sistema ao banco de dados. Na pasta routes, encontram-se os componentes responsáveis pela manipulação dos dados dos usuários, produtos, lojas, pedidos e compra. Vale ressaltar que a integração do backend com o frontend ocorre através da API Axios.

#### Tabela e Diagrama

A tabela abaixo relaciona cada componente utilizado a sua respectiva responsabilidade: 
<html>
<body>
<!--StartFragment-->

Nome do componente (.js) | Responsabilidade
-- | --
app | Integra o sistema ao banco de dados MongoDB, inclui as rotas e inicializa o framework Express 
carrinho | Componente utilizado adição e exclusão de produto(s) para compra, a partir das informações de usuário e produto 
lojas | Componente utilizado para armazenar informações sobre o cadastro da loja, bem como nome, endereço, animais atendidos, contato e site
lojasInfo | Componente utilizado para o gerenciamento das lojas (adição, remoção e atualização) das informações
pedido | Componente utilizado para verificação de pedidos
produtos | Componente utilizado para o gerenciamento dos produtos de determinada loja (adição, remoção, verificação e atualização)
produtoInfo | Componente utilizado para atribuir o produto ao usuário e a loja
usuario | Componente utilizado para gerenciamento (adição, remoção, atualização e verificação) de usuários

<!--EndFragment-->
</body>
</html>

A imagem a seguir representa o diagrama de pacotes referente aos componentes da tabela:

![diagrama de pacotes - back](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_6/assets/95715418/30d27fb4-3b21-4a30-a0c5-79d4b3e6fc70)

[Link](https://lucid.app/lucidchart/6a46366e-20c5-49f1-a8a0-4859a457d122/edit?viewport_loc=-331%2C-71%2C3037%2C1311%2C0_0&invitationId=inv_4b540bbe-6e3c-4601-890b-d08f2b5ead73)

## Documentação to be

### Introdução
Atualmente o projeto segue uma arquitetura em camadas e de cliente-servidor, recomendamos que essas arquiteturas sejam mantidas pois são as mais apropriadas para o desenvolvimento WEB, no entanto, algumas alterações nas organizações de pastas são recomendáveis para melhorar a escalabilidade do projeto.

* [Backend](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_6/tree/main/back)
* [Frontend](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_6/tree/main/front)

### Backend
Segundo o conceito de Single-responsibility principle cada componente deve ter apenas uma função, no estado atual a pasta de Routes está sendo usado para mais funcionalidades do que o necessário, portanto, para o Backend, recomendamos a reorganização do código para um modelo com Controller, Model e Routes. sendo a responsabilidade de cada um as seguintes

<html>
<body>
<!--StartFragment-->

Módulo | Responsabilidade
-- | --
Routes | Módulo que define as rotas para cada funcionalidade do sistema.
Controller | Módulo que interage com o front-end realiza a lógica e regras de negócio das requisições
Model | Módulo que manipula e modela a estrutura do banco de dados.
App | Ponto de partida do Back-end. É nesse arquivo que é feita a conexão com o MongoDB. Esse arquivo inicia o App Express e inclui o arquivo de rotas.

<!--EndFragment-->
</body>
</html>

![image](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_6/assets/97916637/7bf2c804-038c-4f45-85c7-d3b2242702ea)

### Frontend

Para o front-end recomendamos uma reorganização na pasta de componentes, outra melhoria seria a troca dos arquivos chamados "index.js" e "style.css" para suas funções verdadeiras pois isso melhora a legibilidade do código além disso seria bom a exclusão de um dos arquivos "assets" (há um dentro de public e outro dentro de src) pois pode ser confuso qual utilizar.

Exemplo de reorganização de pastas:

![image](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_6/assets/97916637/87eb66f1-a1fe-4d2d-9ae1-656761b3764c)


### Padrões de Software Sugeridos:
* Decorator: Esse padrão é útil pois ele cria um modelo padrão que pode ser incrementado com novas funcionalidades e aparências distintas, para esse projeto ele será útil pois ele possui duas principais instancias, a do usuário loja e a do usuário comprador. Os desenvolvedores podem criar telas básicas para ambos com funcionalidades gerais e incrementar suas funções conforme necessidade do usuário.

* Observer: Para um site de compras é essencial o uso de notificações para compradores e lojistas e o o padrão Observer é muito útil para isso pois ele observa um evento e quando ele acontece envia uma notificação para todos os observadores.

## Sugestões de uso de táticas para melhorar a Performance e Segurança da aplicação.
### Segurança

### Desempenho

