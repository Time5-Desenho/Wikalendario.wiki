# UC07 - Realizar Login

### Histórico de Versões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 26/11/2016 | 1.0 | Criação da Especificação de UC | Arthur Temporim |
---------------------------------------------

### 1. Descrição

O usuário do aplicativo insere seus dados ja cadastrados para efetuar login. Caso não possua cadastro é possível cria-lo.

### 2. Ator Principal

Usuário.

### 3. Condições

#### 3.1  Pré-Condições

Não se aplica.

#### 3.2  Pós-Condições

Cadastro do usuário criado.

## 4. Fluxo de Eventos

### 4.1 Fluxo Básico

Este caso de uso se inicia quando o aplicativo é iniciado.

1. Aparece um formulário com nome de usuário e senha.

  i. Usuário não possui cadastro `[FA01]`

2. Após o término do preenchimento é selecionado a opção de `Entrar`.

3. O usuário é direcionado para o caledário.

### 4.2 Fluxo Alternativo

#### 4.2.1 FA01 Usuário não possui cadastro

1. Aparece um formulário para preenchimento de dados.

2. Após o término do formulário é selecionado a opção de `finalizar o cadastro`.

  i. Algum campo do Cadastro está inválido. `[FE01]`

### 4.3 Fluxos de Exceção

#### 4.3.1. FE01 - Cadastro Inválido

1. Caso algum dado não esteja de acordo com o desejado se deve pedir a correção do dado pelo usuário.