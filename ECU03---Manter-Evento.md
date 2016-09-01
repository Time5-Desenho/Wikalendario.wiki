# ECU03 - Manter Evento

[1. Descrição](#1-descrição)  
[2. Ator Principal](#2-ator-principal)  
[3. Condições](#3-condições)  
[4. Fluxo Básico](#4-fluxo-básico)  
[5. Fluxo Alternativo](#5-fluxo-alternativo)  

### 1. Descrição

O usuário deve criar um evento informando `data`, `hora`, `nome` e `descrição` do evento.

### 2. Ator Principal

Usuário.

### 3. Condições

#### 3.1  Pré-condições

Estar cadastrado na disciplina.

#### 3.2  Pós-condições

Não se aplica.

### 4. Fluxo Básico

Este caso de uso se inicia quando o usuário seleciona a opção de `criar evento`.

1. É selecionado a data desejada para criar evento.
2. O usuário informa os dados do evento.
2.1. Algum campo do envento está inválido.
3. O Evento é criado com sucesso.

### 5. Fluxo Alternativo
2.i. Caso algum dado não esteja de acordo com o desejado se deve pedir a correção do dado pelo usuário.