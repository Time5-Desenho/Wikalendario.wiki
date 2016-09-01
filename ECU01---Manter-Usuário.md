# ECU01 - Manter Usuário

[1. Descrição](#1-descrição)  
[2. Ator Principal](#2-ator-principal)  
[3. Condições](#3-condições)  
[4. Fluxo Básico](#4-fluxo-básico)  
[5. Fluxo Alternativo](#5-fluxo-alternativo)  

### 1. Descrição

Quando o visitante baixa o aplicativo, ele deve criar o seu cadastro informando dados como `nome`, `email` e `senha`. Assim seu cadastro como usuário é criado.

### 2. Ator Principal

Usuário.

### 3. Condições

#### 3.1  Pré-condições

Ter o aplicativo instalado em seu dispositivo Android.

#### 3.2  Pós-condições

Não se aplica.

### 4. Fluxo Básico

Este caso de uso se inicia quando o usuário seleciona a opção de `criar cadastro`.

1. Aparece um formulário para preenchimento de dados.
2. Após o término do formulário é selecionado a opção de `finalizar o cadastro`.
  1. Algum campo do Cadastro está inválido.
3. Usuário cadastrado com sucesso.

### 5. Fluxo Alternativo
2.i. Caso algum dado não esteja de acordo com o desejado se deve pedir a correção do dado pelo usuário.