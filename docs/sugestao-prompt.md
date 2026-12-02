# Preenchimento do modelo com auxílio de IA

Para auxiliar no preenchimento do modelo de documentação, o desenvolvedor pode enviar a seguinte instrução ao LLM utilizado durante a tarefa de desenvolvimento.

## Sugestão de prompt

A tarefa de desenvolvimento foi concluída. Analise o histórico disponível desta interação e elabore um registro de documentação dos *prompts* utilizados, seguindo a estrutura apresentada abaixo.

O objetivo é preservar as informações relevantes sobre a tarefa, permitindo sua compreensão e possível reutilização por outros desenvolvedores.

**Instruções gerais:**

Extraia apenas informações identificáveis no histórico da interação. Não invente requisitos, exemplos, restrições ou resultados.

Consolide informações distribuídas entre diferentes *prompts*, considerando os refinamentos e as alterações realizados ao longo da tarefa.

Nenhum campo ou subcampo é obrigatório. Omita aqueles para os quais não existam informações suficientes.

Utilize linguagem técnica, objetiva e concisa, evitando redundâncias.

Diferencie as informações solicitadas pelo desenvolvedor dos resultados efetivamente implementados ou validados.

Organize o resultado em *Markdown*, utilizando a estrutura a seguir.

**1. Objetivo da tarefa**

Descreva a finalidade da tarefa de desenvolvimento e o que se pretendia alcançar com o código solicitado.

**2. Contexto de uso**

- Domínio e cenário de aplicação: identifique a área ou situação em que a solução será utilizada.
- Sistema ou componente relacionado: identifique o sistema, módulo ou funcionalidade associado à tarefa.
- Integrações com outros componentes: descreva interações com módulos, serviços ou estruturas de dados, quando identificadas.

**3. Exemplos**

Registre exemplos fornecidos durante a interação para demonstrar o comportamento esperado do código. Não crie exemplos adicionais.

**4. Pré-condições e pós-condições**

- Formato dos dados de entrada e saída: descreva os tipos, formatos e estruturas dos dados utilizados.
- Pré-condições: identifique condições necessárias antes da execução do código.
- Pós-condições: descreva propriedades ou resultados esperados após a execução.

**5. Restrições técnicas**

- Tecnologias e dependências: identifique linguagens, bibliotecas, *frameworks* e versões exigidas ou limitadas.
- Padrões e requisitos de implementação: registre regras de codificação e diretrizes arquiteturais estabelecidas.
- Requisitos não funcionais: identifique exigências relacionadas a desempenho, segurança, compatibilidade ou outras propriedades de qualidade.

**6. Sequência de *prompts***

Apresente três componentes gerais referentes ao conjunto da interação:

- Descrição do problema: sintetize a situação ou necessidade que motivou a tarefa.
- Comportamento esperado: descreva o resultado pretendido com a sequência de instruções.
- Critério de aceite: registre as condições estabelecidas para considerar a solução adequada.

Em seguida, apresente os *prompts* originais utilizados na tarefa, numerados e organizados em ordem cronológica.

Preserve o texto integral de cada *prompt*, sem reformulações ou resumos. Não inclua esta solicitação de documentação no histórico.

Caso o histórico esteja incompleto ou alguma instrução original não esteja disponível, informe essa limitação, sem reconstruir conteúdos ausentes.

Resultado esperado: apresente somente a documentação estruturada, pronta para revisão pelo desenvolvedor e posterior inclusão no Confluence.

---

## Orientações de utilização

1. Realize uma tarefa de desenvolvimento de software com auxílio de um LLM.
2. Ao concluir a tarefa, copie e envie o prompt sugerido acima na mesma conversa.
3. Revise as informações organizadas pelo LLM.
4. Transfira as informações para as respectivas páginas do modelo de documentação no Confluence.

A utilização desta estratégia é opcional. O desenvolvedor também pode optar pelo preenchimento manual do modelo.

---

[Voltar à página inicial do repositório](../README.md)
