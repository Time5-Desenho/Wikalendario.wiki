### Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|01/09/2016| 0.1 | Adicionando os tópicos ao documento| Renata Soares|
|01/09/2016| 0.2 | Introdução, metas e restrições da arquitetura, visão dos casos de uso e tamanho e desempenho| Renata Soares|

-----------------------------------------

[1. Introdução](#1-introdução)    
[2. Representação da Arquitetura](#2-representação-da-arquitetura)    
[3. Metas e Restrições da Arquitetura](#3-metas-e-restrições-da-arquitetura)   
[4. Visão dos Casos de Uso](#4-visão-dos-casos-de-uso)    
[5. Visão Lógica](#5-visão-lógica)    
[6. Tamanho e Desempenho](#6-tamanho-e-desempenho)      
[7. Qualidade](#7-qualidade)
[8. Referências Bibliográficas](#8-referências-bibliográficas)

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
* O banco de dados será implementado com _SQlite_ que é uma biblioteca desenvolvida na linguagem de programação C que implementa um banco de dados SQL.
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