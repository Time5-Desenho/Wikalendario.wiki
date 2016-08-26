### Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 22/08/2016 | 0.1 | Adicionando tópicos ao documento | Renata Soares |
| 22/08/2016 | 0.2 | Adicionando introdução | Arthur Temporim |
| 24/08/2016 | 0.3 | Adicionando as faixas de qualidade | Renata Soares |
| 24/08/2016 | 0.4 | Adicionando recursos e restrições | Mateus Manuel |
| 25/08/2016 | 0.5 | Adicionando Posicionamento | Arthur Temporim |

-----------------------------------------

[1. Introdução](#1-introdução)  
[2. Posicionamento](#2-posicionamento)  
[3. Descrição dos Envolvidos e dos Usuários](#3-descrição-dos-envolvidos-e-dos-usuários)  
[4. Visão Geral do Produto](#4-visão-geral-do-produto)  
[5. Recursos do Produto](#5-recursos-do-produto)  
[6. Restrições](#6-restrições)  
[7. Faixas de Qualidade](#7-faixas-de-qualidade)  

-------------------------------------------

### 1. Introdução

#### 1.1 Finalidade

Este documento tem como finalidade trazer uma visão comum do projeto para todos os envolvidos, tornando os objetivos e características mais claros sobre o Wikalendario.

#### 1.2 Escopo

O escpo deste projeto consiste na criação de um calendário colaborativo tendo seu conteúdo criado por seus usuários, e sendo usando por mais usuários. Compartilhar atividades, avaliações ou trabalhos em comum com mais alunos interessados nesse conteúdo.

#### 1.3 Visão geral

Os alunos da Faculdade do Gama (UnB - FGA) escolhem as disciplinas que vão cursar durante o semestre, e cada um se organiza de acordo com a demanda de cada disciplina, porém todos os alunos tem que verificar cada data dos eventos de cada matéria. O Wikalendário busca solucionar este problema tornando as atividades de alunos de mesmas disciplinas visíveis a todos, deixando os eventos públicos para os alunos cadastrados e dando a oportunidade de cada um se organizar sabendo a data de cada atividade.

### 2. Posicionamento

#### 2.1  Oportunidade de Negócios

Todos os alunos da FGA (Faculdade do Gama) tem o trabalho individual de se organizar levando em conta todas as atividades das disciplinas cursadas no semestre. Um calendário colaborativo torna público as atividades relevantes aos alunos das mesmas matérias poupando o trabalho invidual e a possível perda de atividades.

#### 2.2  Descrição do Problema

| Descrição do | problema |
|---|---|
| O problema de | perda de tempo na organização das atividades |
| afeta | os alunos da FGA |
| cujo imacto é | esquecimento de data de atividades das disciplinas |
| uma boa solução seria | um calendário compartilhado onde outros alunos também informam as datas das atividades. |


-----------------------------------------

#### 2.3  Sentença de Posição do Produto


| Descrição do | produto |
|---|---|
| Para | todos os alunos da FGA matriculados em disciplinas |
| Que | querem se organizar com um calendário compartilhado |
| o Wikalendário | é um aplicativo Android |
| Que | compartilha eventos das disciplinas |
| Diferente de |  |
| Nosso produto |  |

### 3. Descrição dos Envolvidos e dos Usuários

#### 3.1  Resumo dos Envolvidos

#### 3.2  Resumo dos Usuários

#### 3.3  Ambiente do Usuário

#### 3.4  Perfis dos Envolvidos

#### 3.5  Perfis dos Usuários

#### 3.6 Principais Necessidades dos Usuários ou dos Envolvidos

#### 3.7  Alternativas e Concorrência

### 4. Visão Geral do Produto

#### 4.1. Perspectiva do Produto

#### 4.2. Resumo dos Recursos

### 5. Recursos do Produto

O Wikalendário tem a missão de conseguir contemplar as necessidades usuais de um estudante em termos de gerenciamento de eventos e atividades de suas disciplinas. Dessa forma conterá os seguintes recursos: 

* Colaboração em eventos, proporcionando ao usuário cooperar na adição de informações dos eventos e até mesmo a criação de novos eventos, 

* Organização em grupos, pois em certas ocasiões os eventos que ocorrem na disciplina se limitam a um círculo de estudantes. Dessa maneira será possível criar grupos e adicionar pessoas ao mesmo.

* Notificações para indicar ações dentro de uma disciplina ou grupo, bem como lembretes de eventos.

<!-- * Gerenciamento da conta de usuário, para que se consiga criar, deletar a conta e atualizar e verificar as suas informações. Recurso planejado para que se tenha uma identificação de cada pessoa dentro do sistema. -->

### 6. Restrições

Devido a proposta do Wikalendario, nota-se a restrição da necessidade de um serviço de internet para ter acesso a informação atualizada dos eventos das disciplinas em que se estiver colaborando. Outra restrição presente é a disponibilidade das informações das disciplinas que estão sendo ofertadas em determinado semestre, para que se consiga automatizar o processo de cadastramento de matérias no sistema.

### 7. Faixas de Qualidade

#### 7.1 Restrições de Implementação

O projeto será desenvolvido na linguagem de programação _Java_ para o sistema operacional _Android_ seguindo a arquitetura MVC (_Model-View-Controller_).

#### 7.2 Requisitos do Sistema

O acesso ao aplicativo será realizado atrás de aparelhos eletrônicos que portam o sistema operacional _Android_ a partir da versão 4.4 KitKat. Será necessário o uso de um serviço de _internet_ para usufruir das funcionalidades do aplicativo.

#### 7.3 Requisito de Design

O design será desenvolvido em XML e deverá ser intuitivo e um facilitador para o usuário.

#### 7.4 Requisito de Portabilidade 

O aplicativo estará disponível na _Google Play_ e será portável em aparelhos que possuam o sistema operacional _Android_ a partir da versão mínima 4.4 KitKat.

#### 7.5 Requisito de Confiabilidade

O sistema irá garantir a persistência e a integridade das informações/datas disponibilizadas pelos usuários.
 
#### 7.6 Requisito de Privacidade

O sistema se responsabilizará pela privacidade dos dados pessoais informados no cadastro pelo usuário.