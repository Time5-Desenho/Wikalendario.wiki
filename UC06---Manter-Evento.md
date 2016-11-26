# UC06 - Manter Evento

### Histórico de Versões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 25/08/2016 | 0.1 | Criação da Especificação do UC | Arthur Temporim |
| 10/09/2016 | 1.0 | Atualização da Especificação do UC | João Vitor Araujo |
| 26/11/2016 | 0.1 | Atualização da Especificação do UC | Arthur Temporim |
---------------------------------------------

### 1. Descrição

O usuário deve criar um evento informando `data`, `hora`, `nome` e `descrição` do evento.

### 2. Ator Principal

Usuário.

### 3. Condições

#### 3.1  Pré-condições

Estar cadastrado na disciplina.

#### 3.2  Pós-condições

Não se aplica.

## 4. Fluxo de Eventos

### 4.1 Fluxo Básico

Este caso de uso se inicia quando o usuário seleciona a opção `criar evento`.

1. É selecionado a data desejada para criar evento.

2. O usuário informa os dados do evento. `[FA01]`

  i. Algum campo do envento está inválido. `[FE01]`

3. O Evento é criado com sucesso.

### 4.2 Fluxo Alternativo

#### 4.2.1 FA01 - Ocorrência de erro

i. Caso algum dado não esteja de acordo com o desejado se deve pedir a correção do dado pelo usuário.

### 4.3 Fluxo de Exceção

1. Caso algum dado não esteja de acordo com o desejado se deve pedir a correção do dado pelo usuário.