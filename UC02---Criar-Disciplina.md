# UC02 - Criar Disciplina

### Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
| 28/08/2016 | 0.1 | Criação do Caso de Uso | Arthur Temporim |
| 31/08/2016 | 0.1 | Atualização do Caso de Uso | Arthur Temporim |

-------------------------------------------------------------------------

## 1. Descrição

Este caso de uso é destinado principalmente ao administrador com as funções de Criar as disciplinas usadas no **Wikalendário**. A ação de inserção de todas as disciplinas é feita via *parser*, porém o Administrador também tem a opção de criar disciplinas de forma manual.

## 2. Ator Principal

Administrador.

## 3. Condições

#### 3.1  Pré-condições

Estar logado no sistema.

#### 3.2  Pós-condições

Não se aplica.

## 4. Fluxo de Eventos

### 4.1 Fluxo Básico

Este caso se inicia executando o `script` de aplicação do *parser*.

1. Execução do parser com Sucesso.

1.1 Algum erro ocorre na execução do `script`.

2. Adicionar disciplina manualmente pela interface.

### 4.2 Fluxo Alternativo

1.1 Com a ocorrência de erros, a execução do *parser* deve ser verificada.