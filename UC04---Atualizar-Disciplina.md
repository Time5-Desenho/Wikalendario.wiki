# UC04 - atualizar Disciplina

### Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 17/09/2016 | 0.1 | Criação do Caso de Uso | Arthur Temporim |
| 19/09/2016 | 0.5 | Atualização do Caso de Uso | Arthur Temporim |


-------------------------------------------------------------------------

## 1. Descrição

O Administrador pode atualizar os dados das disciplinas de acordo com mudanças acontecidas após a execução do parser.

## 2. Ator Principal

Administrador.

## 3. Condições

#### 3.1  Pré-condições

[UC02](https://github.com/Time5-Desenho/Wikalendario/wiki/UC02---Criar-Disciplina) implementado.
Ter selecionado a opção de disciplinas.

#### 3.2  Pós-condições

Dados da disciplina atualizados.

## 4. Fluxo de Eventos

### 4.1 Fluxo Básico

Este caso de uso se inicia quando o usuário seleciona a opção *editar disciplinas*.

1. Os campos da *disciplina* ficam disponíveis para edição.

2. O Administrador atualiza os dados desejados.

3. A opção de *salvar alterações* é selecionada.

  i. A alteração não é salva no base de dados. `[FA01]`

### 4.2 Fluxo Alternativo

#### 4.2.1 FA01 - Ocorrência de erro

1. Caso a alteração não seja salva, o sistema deve retornar um erro para o administrador indicando o problema.

### 4.3 Fluxo de Exceção

Não se aplica.
