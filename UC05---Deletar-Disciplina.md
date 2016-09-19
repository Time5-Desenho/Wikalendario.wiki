# UC05 - Deletar Disciplina

### Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 17/09/2016 | 0.1 | Criação do Caso de Uso | Arthur Temporim |
| 19/09/2016 | 0.5 | Atualização do Caso de Uso | Arthur Temporim |


-------------------------------------------------------------------------

## 1. Descrição

O Administrador pode deletar uma disciplina existente na base de dados.

## 2. Ator Principal

Administrador.

## 3. Condições

#### 3.1  Pré-condições

[UC02](https://github.com/Time5-Desenho/Wikalendario/wiki/UC02---Criar-Disciplina) implementado.

Administrador ter selecionado a `disciplina` desejada.

Ter selecionado a `disciplina`.

#### 3.2  Pós-condições

`Disciplina` selecionada deletada da base de dados.

## 4. Fluxo de Eventos

### 4.1 Fluxo Básico

Este caso de uso se inicia quando o usuário seleciona a opção `deletar disciplinas`.

1. Administrador seleciona a opção `Deletar disciplina`.

2. É apresentado uma tela de confirmação da operação

3. Administrador confirma operação.

  i. Administrador cancela operação. `[FA01]`

### 4.2 Fluxo Alternativo

#### 4.2.1 FA01 - Cancelamento

  i. O sistema volta para tela da *disciplina*.

### 4.3 Fluxo de Exceção

Não se aplica.