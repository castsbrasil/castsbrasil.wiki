# Decisões

## Banco de Dados para Desenvolvimento
* Issue: [#2](https://github.com/RubyCastsBrasil/RubyCastsBrasil/issues/2)
* Resolução: Deixar listado no Gemfile as 2 opções (sqlite3 e pg)
* Motivo: Por questão de gosto, cada desenvolvedor usa aquele que preferir

## Funcionalidade para Adicionar Podcasts
* Issue: [#26](https://github.com/RubyCastsBrasil/RubyCastsBrasil/issues/26)
* Resolução: Deixar a decisão funcionalidade para depois do lançamento da plataforma.
* Motivo : Foco no lançamento da Plataforma

## Esquema de Permissões e Funcionamento Geral da Plataforma
* Issue: [#28](https://github.com/RubyCastsBrasil/RubyCastsBrasil/issues/28)
* Resolução: Criar uma plataforma de disponibilização de podcasts baseado no StackOverflow
* Motivo : O Gerenciamento da Aplicação não irá ficar nas mãos de um grupo, mas sim da comunidade como um todo

## Filosofia De Desenvolvimento
* Issue: [#30](https://github.com/RubyCastsBrasil/RubyCastsBrasil/issues/30)
* Resolução: Definir as milestones iniciais de acordo com o RoadMap e definir funcionalidades na medida que for abrindo/fechando as milestones.
* Motivo: Diminuição do tempo necessário de planejamento antes de começar a desenvolver sem perder o foco (milestones)

## Utilização de Serviços de Hosting de vídeos
* Issue: [#41](https://github.com/RubyCastsBrasil/RubyCastsBrasil/issues/41)
* Resolução: Utilizar serviçoes de hospedagem de vídeo e disponibilizar para o usuário 2 opções:
  * Colocar a url do vídeo (Préviamente upado para algum serviço)
  * Escolher um serviço no momento de criação para que o vídeo seja upado.
* Motivo: Diminuição da carga no servidor (recursos).

## Complexidade e Usabilidade na Autenticação
* Issue: [#49](https://github.com/RubyCastsBrasil/RubyCastsBrasil/issues/49)
* Resolução: Diminuir a quantidade de autenticadores Sociais:
  * Remover autenticação pela twitter, facebook e linkedin
  * Manter Login pelo github e por email
* Motivo: Simplificação do sistema a nível de código e da experiência do usuário

## Linguagem utilizada no projeto (Documentação, issues, commits e pull requests)
* Issue: [#56](https://github.com/RubyCastsBrasil/RubyCastsBrasil/issues/56)
* Resolução: Utilizar inglês somente para código
* Motivo: Como a intuito do projeto e disponibilizar conteúdo em português faz sentido que o projeto todo seja em português com excessão do código que será em inglês pois o framework (Rails) funciona muito bem em inglês sem precisar trabalhar com inflectors como é no caso do Português.

## Fluxo
* Issue: [#45](https://github.com/RubyCastsBrasil/RubyCastsBrasil/issues/45)
* Resolução: 
> 1 - **Procurar e assistis casts**

* Isso ja foi até mencionado na issue #31 pelo @lucasmpereira e eu acho bem válido termos um esquema de categorias e tags para facilitar a navegação pelo site e encontrar casts relacionados a certo assunto em específico.
* Acredito que os casts poderiam ser assistidos no site mesmo usando algum player *embed*.

> 2 - **Postar um cast**

* Como ja foi definido na issue #41 a gente vai usar um serviçõ de hospedagem de vídeos mas eu acho interessante a gente dar a opção do cara postar o link ou ja conseguir fazer o upload para um desses serviços suportados a partir do próprio sistema.

> 3 - **Mecanismo de aprovação de cast (por pontos e por alguém com permissões)**

* Eu pensei em alguns números mas eles podem/devem ser alterados:
- Postar um cast -> 25 pontos
- Receber um like em um cast -> 5 pontos
- Cast aprovado pela comunidade -> 10 pontos (Necesário aprovação de pelo menos 5 usuários com mais de 500 pontos)
- Existem mais coisas para se computar aqui, mas eu só coloquei uma idéia inicial para simplificar

> 4 - **Quais casts mostrar na página inicial?**

* Pensei em postar cada cast publicado na página pessoal do autor e nas respectivas categorias.
* E a cada semana, os casts com mais likes iriam para um sistema de votação, onde somente usuários com XXX reputação poderiam votar uma única vez em apenas 1 dos top 3 e o mais votado é publicado na página inicial.
* Dessa forma todos poderiam postar casts e os melhores casts iriam para a páginal inicial, mantendo a idéia do sistema não depender de um grupo específico para se manter funcionando.