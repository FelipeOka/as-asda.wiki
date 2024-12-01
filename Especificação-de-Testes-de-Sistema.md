## 1. Teste de Casos de Uso

### 1.1. CSU | E1 - Adicionar Aluno

#### Tabela de Cenários

| **Cenários** | **Sequência de Fluxos**              |                       |            
|:-------------|:------------------------------------:|:---------------------:|
| Cenário 01   | Fluxo principal                      |                       |
| Cenário 02   | Fluxo principal                      | Fluxo alternativo 6.a |
| Cenário 03   | Fluxo principal                      | Fluxo alternativo 6.b |

#### Tabela de Decisão

|Tabela de Cenários                                  |

| **Cenários** | **Cenário 01** | **Cenário 02** | **Cenário 03** |           
|:----------|:---------|:----------|:----------|
| Dados do Aluno | Válido | Inválido | Faltando |
| Pós-condição | Cadastrado | Erro: dados inválidos <br> Solicitar correção | Erro: faltando dados <br> Solicitar preenchimento dos campos obrigatórios |

#### Roteiro de Teste

##### Cenário 1
1. Assegurar que o aluno não esteja cadastrado.
2. Utilizando o driver de teste, especificar a pasta em que será executado o caso de teste.
3. Executar o teste com dados do aluno válidos:
   1. Verificar se os campos estão vazios.
   2. Inserir os dados.
   3. Clicar no botão de "Confirmar cadastro".
4. Verificar se foi confirmada a filiação do Aluno e se foi fornecido o número de filiado.

