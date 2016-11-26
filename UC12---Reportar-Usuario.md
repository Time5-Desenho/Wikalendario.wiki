# UC12 - Reportar Usuário

### Histórico de Versões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 26/11/2016 | 0.1 | Criação da Especificação do UC | Arthur Temporim |
---------------------------------------------

### 1. Descrição

O usuário do aplicativo reporta alguma atitude não autorizada de outros usuários ao administrador.

### 2. Ator Principal

Usuário.

### 3. Condições

#### 3.1  Pré-Condições

Estar logado.

#### 3.2  Pós-Condições

Não se aplica.

## 4. Fluxo de Eventos

### 4.1 Fluxo Básico

Este caso de uso se inicia quando o usuário seleciona a opção `denunciar`.

1. Aparece um formulário para preenchimento do motivo do report.

2. Após o término do formulário é selecionado a opção de `denunciar`.

  i. Algum campo do Cadastro está inválido. `[FE01]`

### 4.2 Fluxo Alternativo

Não se aplica.

### 4.3 Fluxos de Exceção

#### 4.3.1. FE01 - Report Inválido

1. Caso algum dado não esteja de acordo com o desejado se deve pedir a correção do dado pelo usuário.