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