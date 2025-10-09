O objetivo dessa documentação é gerar entendimento sobre as principais decisões técnicas tomadas durante o desenvolvimento do projeto para que nos anos seguintes, os desenvolvedores que adicionarão novas funcionalidades possam compreender o que e por que optou-se por determinados caminhos.

```js
// Bem-vindo à documentação técnica do projeto Expo Tech
console.log('Hello World!');
```

### Principais tecnologias utilizadas
- DevOps
  - GCP - _Cloud_
  - Github - _Versionamento_
  - Github Actions - _CI & CD_
  - Render - _QA_
- Banco de dados
  - MongoDB
- Back-end
  - Python
  - FastAPI
- Front-end
  - JavaScript
  - NextJS
- UI/UX
  - Figma
- BI
  - PowerBI

### Decisões 
#### Utilização de MongoDB
Optamos por um banco de dados não relacional orientado a documentos de esquema flexível por conta de algumas características do projeto:
- grande tendência de alteração no modelo de dados ao longo do tempo
- grande quantidade de entidades auxiliares (o embedding em documentos reduz a complexidade de JOINs do SQL

#### Utilização de FastAPI
Optamos por FastAPI como framework de Back-end por alguns motivos:
- simplicidade da sintaxe
- familiaridade dos devs com python
- facilidade para manter em anos seguintes

#### Autenticação do usuário
- Cadastro
  - E-mail
  - Senha
  - Idade
  - Como conheceu a feira
  - Qual perfil você se encaixa (Visitante, Expositor, Colaborador)
    - Aluno pede a turma. 
    - Colaborador pede a empresa. 
    - Expositor não pede o projeto nessa versão, pois construirão dashboard para ver suas informações de avaliação

- O login será apenas via e-mail
- O e-mail será usado como identificação e para validar a conta
- Usuários com cargos maiores que visitante e expositores terão suas contas criadas previamente e receberão seus acessos via e-mail
