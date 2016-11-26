# UC10 - Manter Comentário

### Histórico de Versões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 26/11/2016 | 0.1 | Criação da Especificação do UC | Arthur Temporim |
---------------------------------------------

### 1. Descrição

O usuário do aplicativo cria um comentário em um evento.

### 2. Ator Principal

Usuário.

### 3. Condições

#### 3.1  Pré-Condições

Ter permissão de visualizar o comentário.

#### 3.2  Pós-Condições

Outros alunos podem visualizar o comentário do evento.

## 4. Fluxo de Eventos

### 4.1 Fluxo Básico

Este caso de uso se inicia quando o estudante seleciona a opção de `comentar`.

1. Aparece um formulário para preenchimento o comentário

2. Após o término do formulário é selecionado a opção de `comentar`.

3. Após a criação do comentário o usuário pode:

  i. Visualizar comentário `[FA01]`

  ii. Excluir comentário `[FA02]`

### 4.2 Fluxo Alternativo

#### 4.2.1 FA01 - Visualizar comentário

1. O usuário visualiza seu próprio comentário na mesma página.

#### 4.2.3 FA02 - Excluir comentário

1. O usuário escolhe a opção de excluir comentário.
2. O sistema exibe uma mensagem de confirmação.
3. O usuário confirma a exclusão.
4. O usuário é redirecionado para a página de evento.

### 4.3 Fluxos de Exceção

Não se aplica.