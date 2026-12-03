# Modelo de Documentação de Prompts para Geração de Código

## Sobre o projeto

Este repositório disponibiliza um modelo de documentação de prompts utilizados em tarefas de geração de código com modelos de linguagem de grande escala (LLMs), desenvolvido no contexto de um Trabalho de Conclusão de Curso (TCC) em Ciência da Computação na Universidade Estadual Paulista (UNESP).

A proposta tem como objetivo facilitar o registro, o compartilhamento e a reutilização do conhecimento adquirido durante as interações com LLMs no desenvolvimento de software.

## Estrutura do modelo

O modelo de documentação completo, incluindo seus campos, subcampos e instruções de preenchimento, pode ser consultado diretamente neste repositório, sem a necessidade de criar
uma conta no Confluence.

[Visualizar o modelo de documentação](modelo/README.md)

O modelo é composto por cinco elementos principais:

- **Objetivo da tarefa:** finalidade da tarefa de desenvolvimento.
- **Contexto de uso:** informações sobre o ambiente e o cenário de desenvolvimento.
- **Exemplos:** referências que auxiliam na compreensão da tarefa.
- **Pré-condições e pós-condições:** condições anteriores à execução da tarefa e condições esperadas após sua conclusão.
- **Restrições técnicas:** requisitos e limitações técnicas associados à tarefa.

Além desses elementos, o modelo contempla o registro da sequência de prompts utilizados durante a realização de uma tarefa, considerando que uma mesma tarefa pode envolver múltiplas interações com o LLM.

Todos os campos e subcampos são opcionais e devem ser preenchidos conforme sua pertinência à tarefa documentada.

## Como participar da pesquisa

### 1. Obtenha o modelo

[Baixe o modelo de documentação (.zip)](https://github.com/squassa/modelo-documentacao-prompts/raw/refs/heads/main/modelo-documentacao.zip).

### 2. Configure o Confluence

O modelo foi implementado no Confluence e pode ser utilizado gratuitamente.

Acesse ou crie uma instância do Confluence e importe o arquivo ZIP disponibilizado neste repositório.

Consulte o [tutorial de importação](docs/tutorial-importacao.md) para instruções detalhadas.

### 3. Experimente o modelo

Realize uma tarefa de desenvolvimento de software que envolva a utilização de um LLM para geração de código.

Ao concluir a tarefa, utilize o modelo para documentar os prompts e as informações pertinentes às interações realizadas.

O preenchimento pode ser realizado manualmente ou com o auxílio do próprio LLM, a partir do histórico de interações.

Caso opte por utilizar o próprio LLM para extrair as informações que serão documentadas, segue uma [sugestão de prompt](docs/sugestao-prompt.md) para auxiliar nesse processo.

### 4. Responda ao formulário de avaliação

Após experimentar o modelo, responda ao formulário de avaliação:

**[Acessar o formulário de avaliação](https://forms.gle/VttsDELViET89n5j6)**

Seu feedback contribuirá para a avaliação da clareza, da aplicabilidade e da utilidade do modelo, bem como para a identificação de possíveis melhorias.

## Materiais de apoio

| Material | Descrição |
|---|---|
| [Modelo de documentação](modelo-documentacao.zip) | Arquivo para importação no Confluence. |
| [Tutorial de importação](docs/tutorial-importacao.md) | Instruções para configuração e importação do modelo. |
| [Sugestão de prompt](docs/sugestao-prompt.md) | Sugestão de prompt para enviar ao LLM caso opte por utilizá-lo para extrair os dados que serão documentados. |
| [Visualizar modelo de documentação](modelo/README.md) | Versão navegável do modelo completo em Markdown, sem necessidade de acesso ao Confluence. |

## Observações

- Não é necessário contratar um plano pago do Confluence.
- Cada participante utiliza uma cópia independente do modelo.
- Não é necessário publicar ou compartilhar a documentação preenchida.
- Evite utilizar informações confidenciais, credenciais ou dados pessoais de terceiros durante a experimentação.

Agradeço muito sua participação e colaboração com a pesquisa.
