-----------------------------------------

[1. Introdução](#1-introdução)    
[2. Representação da Arquitetura](#2-representação-da-arquitetura)    
[3. Metas e Restrições da Arquitetura](#3-metas-e-restrições-da-arquitetura)   
[4. Visão dos Casos de Uso](#4-visão-dos-casos-de-uso)    
[5. Visão Lógica](#5-visão-lógica)    
[6. Tamanho e Desempenho](#6-tamanho-e-desempenho)      
[7. Qualidade](#7-qualidade)     
[8. _Technical Memo_](#8-technical-memo)     
[9. Referências Bibliográficas](#9-referências-bibliográficas)      

-----------------------------------------

### 1. Introdução

Este documento elucida todas as decisões arquiteturais realizadas no projeto que serão descritas e justificadas de forma que todos os envolvidos do projeto estejam cientes das características e padrões que a arquitetura possuirá. As decisões serão tomadas com base no contexto que o projeto está inserido e instituirão boas práticas aos desenvolvedores.

### 2. Representação da Arquitetura

O estudo para a escolha de um padrão de projeto ainda não foi concluído.

### 3. Metas e Restrições da Arquitetura

* O aplicativo será desenvolvido em _Java_ versão do JDK 1.8> e só ficará disponível para acesso ao público que utiliza o sistema operacional _Android_.
* A versão mínima do _Android_ para a instalação do aplicativo é a 4.4 KitKat.
* O aplicativo deve possuir uma base de dados robusta que suporte um grande volume de dados.
* O aplicativo será hospedado na _Google Play_.
* O aplicativo deve utilizar os dados disponíveis na [plataforma de matrícula da Universidade de Brasília](https://matriculaweb.unb.br/).
* Os dados devem ser atualizados semestralmente.

### 4. Visão dos Casos de Uso
#### 4.1 Atores
Os atores do sistema são:
* <b>Usuário:</b> O usuário será uma pessoa que está inserida no ambiente acadêmico e esteja interessada em organizar eventos de disciplinas da universidade.
* <b>Administrador:</b> É uma especialização do usuário e é responsável pelo gerenciamento e manutenção do aplicativo.

#### 4.2 Casos de Uso

Os casos de uso estão representados no [diagrama](https://github.com/Time5-Desenho/Wikalendario/wiki/Diagrama-de-Casos-de-Uso).

#### 4.3 Especificação dos casos de uso
* <b>Manter Usuário</b>

Este caso de uso é destinado a todos os atores do sistema possibilitando-o os de cadastrar, editar, listar e excluir o cadastro de um usuário. O usuário só pode realizar essas ações no próprio cadastro e o administrador tem acesso a todos.

* <b>Realizar Login</b>

Este caso de uso é destinado a todos os atores do sistema e consiste em iniciar uma sessão no aplicativo através dos dados do usuário que foram cadastrados previamente.  

* <b>Selecionar disciplina</b>

Este caso de uso é destinado a todos os atores do sistema e consiste na seleção de disciplina que o usuário deseja participar para ter acesso ao eventos e ser notificado quanto a eles.

* <b>Manter Evento</b>

Este caso de uso é destinado a todos os atores do sistema possibilitando-o os de criar, editar, listar e excluir o cadastro de um evento. 

* <b>Visualizar calendário</b>

Este caso de uso é destinado a todos os atores do sistema  e possibilita a visualização de todos os eventos que ocorrerão em todas as disciplinas que o usuário selecionou.

* <b>Manter comentário</b>

Este caso de uso é destinado a todos os atores do sistema possibilitando-o os de criar, editar, listar e excluir comentários. O usuário só pode excluir e editar os próprios comentários e o administrador pode realizar todas as ações em todos os comentários.

* <b>Reportar usuário</b>

Este caso de uso é destinado à denúncias ao comportamento de outros usuários para que seja analisado e avaliado quais ações corretivas devem ser realizadas pelo administrador.

* <b>Manter grupo</b>

Este caso de uso é destinado a todos os atores do sistema possibilitando-o os de criar, editar, listar e excluir grupos em uma disciplina. O usuário só pode realizar essas ações no grupo que está inserido e o administrador em todos os grupos.

* <b>Manter disciplina</b>    

Este caso de uso é destinado somente ao administrador possibilitando-o de criar, editar, listar e excluir disciplinas no aplicativo de acordo com eventuais mudanças nos dados.

* <b>Ler disciplina</b>

Este caso de uso é destinado a todos os atores do sistema e consiste na visualização da disciplina.

* <b>Visualizar log de modificações</b>

Este caso de uso é destinado somente ao administrador possibilitando-o de ver um histórico de modificações que foram feitas pelos usuários em um determinado evento.

* <b>Criar disciplina</b>

Este caso de uso é destinado somente ao administrador possibilitando-o de criar uma disciplina para o aplicativo.

* <b>Atualizar disciplina</b>

Este caso de uso é destinado somente ao administrador possibilitando-o de editar uma disciplina para o aplicativo.

* <b>Deletar disciplina</b>

Este caso de uso é destinado somente ao administrador possibilitando-o de deletar uma disciplina para o aplicativo.

### 5. Visão Lógica

A visão lógica depende do padrão de projeto que será utilizado.

### 6. Tamanho e Desempenho

O aplicativo deve ser desenvolvido de forma que não demande a memória do aparelho eletrônico demasiadamente e deve suportar um grande volume de acessos simultâneos e dados. 

### 7. Qualidade

A qualidade depende do padrão de projeto que será utilizado.

### 8. _Technical Memo_

#### Questão

Tecnologia utilizada para a implementação da persistência de dados do Wikalendário.

#### Resumo da Solução

Utilização do _ORMLite_ para diminuir a complexidade da implementação da persistência de dados da aplicação.

#### Fatores

* _Plugin_ robusto para a criação de tabelas e colunas no banco de dados.
* _Plugin_ robusto para a consulta de dados no banco de dados.
* _Plugin_ robusto para a alteração e exclusão de dados no banco de dados.

#### Solução

A utilização do ORMLite na aplicação que provê as seguintes funcionalidades:

* Simplifica a configuração das classes com a adição de anotações Java.
* Poderosas classes abstratas de objeto de acesso a banco de dados (DAO).
* _QueryBuilder_ flexível para construir facilmente consultas simples e complexas.
* Suporta _MySQL_, _Postgres_, _Microsoft SQL Server_, _H2_, _Derby_, _HSQLDB_ e _Sqlite_ e pode ser estendido a bases de dados adicionais com relativa facilidade.
* Suporte provisório para _DB2_, _Oracle_, _ODBC_ e _Netezza_.
* Manipula instruções SQL "compiladas" para tarefas de consulta repetitivas.
* Suporta objetos "estrangeiros" com o campo de classe sendo o objeto, mas um ID armazenado na tabela do banco de dados.
* Suporte básico para transações de banco de dados.
* Auto gera _SQL_ para criar e soltar tabelas de banco de dados.
* Suporte de configuração do Spring para DAOs e configurações de classe.
* Suporte para configuração de tabelas e campos sem anotações.

#### Motivação

A implementação da persistência de dados na aplicação deve ser simplificada para melhor facilitar o desenvolvimento e portanto o tempo será otimizado. Para isso, é necessário a escolha de um _plugin_ robusto que proporcione a simplificação da implementação e que seja seguro para a aplicação.

#### Alternativas consideradas

Foram analisados outros _plugins_ semelhantes que são o _SugarORM_,o _GreenDAO_, o _Active Android_ e  o _Realm_.

### 9. Referências Bibliográficas

* LARMAN, Craig. Utilizando UML e padrões: uma introdução à análise e ao projeto orientados a objetos e ao desenvolvimento interativo. 3. ed. Porto Alegre: Bookman, 2007.