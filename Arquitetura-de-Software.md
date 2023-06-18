# Arquitetura
## Documentação as is


## Documentação to be

### Introdução
Atualmente o projeto segue uma arquitetura em camadas e de cliente-servidor, recomendamos que essas arquiteturas sejam mantidas pois são as mais apropriadas para o desenvolvimento WEB, no entanto, algumas alterações nas organizações de pastas são recomendáveis para melhorar a escalabilidade do projeto.

* [Backend](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_6/tree/main/back)
* [Frontend](https://github.com/dsm-cefet-rj/ti-2023-1-ti-2023-1_grupo_6/tree/main/front)

### Backend
Segundo o conceito de Single-responsibility principle, no estado atual a pasta de Routes está sendo usado para mais funcionalidades do que o necessário, portanto, para o Backend, recomendamos a reorganização do código para um modelo com Controller, Model e Routes. sendo a responsabilidade de cada um as seguintes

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

