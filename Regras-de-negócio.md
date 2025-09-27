# Tipos de usuário
> No aplicativo da feira ExpoTech identificamos diferentes perfis de usuário/clientes, com necessidades diferentes. Mostrou-se então preciso categoriza-los, identificar suas necessidades e refinar as funcionalidades da aplicação baseada nisso.
> Segue então o refinamento desses usuários, vale pontuar que nem todas as histórias de usuário foram desenvolvidas como funcionalidade.

### Visitante
Pode se cadastrar (rápido ou antecipado). Pode avaliar projetos, mas com peso baixo. Pode visualizar informações da feira (mapa, descrição, datas, edições passadas) e projetos (listagem, descrição, integrantes, filtros, favoritos).

Esse é o perfil de acesso mais básico, todos os outros perfis seguintes (expositor, avaliador e administrador) tem a mesma visualização de telas básica, com acréscimos.

Dentro desse perfil, existem outros sub-cargos, que tem o mesmo acesso a tela e funcionalidades, a única diferença é o peso da avaliação. 

* **Comum**: Avaliação com o peso mais baixo.
* **Professor**: Avaliação com peso baixo.
* **Stakeholder**: Pessoa de negócio relacionada com o projeto de TCC, avalia projetos com peso médio.

### Avaliador
Avalia projetos com peso alto. Tem acesso a resultados, médias e comentários. Pode consultar avaliações de grupos individualmente. Exemplo: professor tech.

### Expositor
Não pode avaliar. Seu perfil está vinculado a um projeto. Ele pode modificar as informações do seu projeto

### Administrador da plataforma
Não avalia. Gerencia perfis (cadastrar, editar, excluir). Controla feiras (abrir/fechar para avaliação). Gerencia projetos (cadastrar, editar, excluir). 

Pode ver todas as avaliações, remover comentários e ter visão geral dos grupos. Exemplo: aluno responsável pelo projeto ExpoTech.

***

# Histórias de usuário
*Pontuado com um X as histórias não aplicadas na V1

### Visitante

  * Como avaliador gostaria de *cadastrar-me rapidamente e/ou antecipadamente*;
  * Como avaliador gostaria de *ver o mapa e informações da feira*;
  * Como avaliador gostaria de *ver as informações e projetos de feiras passadas*;
  * Como avaliador gostaria de *avaliar projetos com acesso rápido e fácil à página de avaliação*;
  * Como avaliador gostaria de *listar projetos, ver descrições e integrantes, pesquisar, filtrar por tag, favoritar*.

### Avaliador

  * Como avaliador gostaria de *avaliar projetos*;
  * Como avaliador gostaria de *ver resultados, médias e avaliações rapidamente*;
  * Como avaliador gostaria de *consultar avaliações e comentários de grupos*;
  * Como avaliador gostaria de *avaliar os projetos com um peso maior*.

### Expositor

  * Como expositor gostaria de *ter meu perfil vincular perfil ao projeto*;
  * X Como expositor gostaria de *ver avaliações e comentários recebidos*;
  * X Como expositor gostaria de *editar as informações do meu próprio projeto*.

### Administrador da plataforma

  * X Como administrador da plataforma gostaria de *cadastrar perfis antecipadamente*;
  * X Como administrador da plataforma gostaria de *gerenciar os dados da plataforma (criar, editar, excluir)*;
  * X Como administrador da plataforma gostaria de *abrir/fechar feiras para avaliação*;
  * X Como administrador da plataforma gostaria de *remover comentários de avaliações*;
  * X Como administrador da plataforma gostaria de *ver avaliações de grupos (individual ou geral)*.