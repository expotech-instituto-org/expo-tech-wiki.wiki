# Tipos de usuário
> No aplicativo da feira ExpoTech identificamos diferentes perfis de usuário/clientes, com necessidades diferentes. Mostrou-se então preciso categoriza-los, identificar suas necessidades e refinar as funcionalidades da aplicação baseada nisso.

> Segue então o refinamento desses usuários, vale pontuar que nem todas as histórias de usuário foram desenvolvidas como funcionalidade.

## Visitante
Pode se cadastrar (rápido ou antecipado). Pode avaliar projetos, mas com peso baixo. Pode visualizar informações da feira (mapa, descrição, datas, edições passadas) e projetos (listagem, descrição, integrantes, filtros, favoritos).

Esse é o perfil de acesso mais básico, todos os outros perfis seguintes (expositor, avaliador e administrador) tem a mesma visualização de telas básica, com acréscimos.

Dentro desse perfil, existem outros sub-cargos, que tem o mesmo acesso a tela e funcionalidades, a única diferença é o peso da avaliação. 

* **Comum**: Avaliação com o peso mais baixo.
* **Professor**: Avaliação com peso baixo.
* **Stakeholder**: Pessoa de negócio relacionada com o projeto de TCC, avalia projetos com peso médio.

## Avaliador
Avalia projetos com peso alto. Tem acesso a resultados, médias e comentários. Pode consultar avaliações de grupos individualmente. Exemplo: professor tech.

## Expositor
Não pode avaliar. Seu perfil está vinculado a um projeto. Ele pode modificar as informações do seu projeto

## Administrador da plataforma
Não avalia. Gerencia perfis (cadastrar, editar, excluir). Controla feiras (abrir/fechar para avaliação). Gerencia projetos (cadastrar, editar, excluir). 

Pode ver todas as avaliações, remover comentários e ter visão geral dos grupos. Exemplo: aluno responsável pelo projeto ExpoTech.

***

# Histórias de usuário
_As histórias que estão pontuadas X não tiverem as funcionalidades desenvolvidas_

## Visitante

  * Como avaliador gostaria de _cadastrar-me rapidamente e/ou antecipadamente_;
  * Como avaliador gostaria de _ver o mapa e informações da feira_;
  * Como avaliador gostaria de _ver as informações e projetos de feiras passadas_;
  * Como avaliador gostaria de _avaliar projetos com acesso rápido e fácil à página de avaliação_;
  * Como avaliador gostaria de _listar projetos, ver descrições e integrantes, pesquisar, filtrar por tag, favoritar_.

## Avaliador

  * Como avaliador gostaria de _avaliar projetos_;
  * Como avaliador gostaria de _ver resultados, médias e avaliações rapidamente_;
  * Como avaliador gostaria de _consultar avaliações e comentários de grupos_;
  * Como avaliador gostaria de _avaliar os projetos com um peso maior_.

## Expositor

  * Como expositor gostaria de _ter meu perfil vincular perfil ao projeto_;
  * X Como expositor gostaria de _ver avaliações e comentários recebidos_;
  * X Como expositor gostaria de _editar as informações do meu próprio projeto_.

## Administrador da plataforma

  * X Como administrador da plataforma gostaria de _cadastrar perfis antecipadamente_;
  * X Como administrador da plataforma gostaria de _gerenciar os dados da plataforma (criar, editar, excluir)_;
  * X Como administrador da plataforma gostaria de _abrir/fechar feiras para avaliação_;
  * X Como administrador da plataforma gostaria de _remover comentários de avaliações_;
  * X Como administrador da plataforma gostaria de _ver avaliações de grupos (individual ou geral)_.