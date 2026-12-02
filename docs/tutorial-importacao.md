# Tutorial de importação do modelo no Confluence

Este tutorial apresenta os passos para importar o modelo de documentação de prompts em uma instância própria do Confluence Cloud. A importação cria uma cópia independente do modelo, que pode ser editada sem modificar a versão original.

## 1. Baixe o modelo

[Baixar modelo-documentacao.zip](../modelo-documentacao.zip?raw=true)

Mantenha o arquivo no formato ZIP, sem descompactá-lo.

## 2. Acesse ou crie uma instância do Confluence

Se você já possui uma instância do Confluence Cloud na qual tem privilégios de administrador do site, pode avançar para a etapa 3. Caso contrário, siga as instruções abaixo:

1. Acesse a página do [Confluence Free](https://www.atlassian.com/software/confluence/free).
2. Clique em **Obtenha grátis** (*Get it free*).
3. Crie uma conta Atlassian ou entre com sua conta existente.
4. Caso já possua uma área de trabalho, selecione **Crie uma nova área de trabalho** se desejar utilizar um ambiente independente.
5. Escolha um nome disponível para o novo site e conclua a configuração utilizando o plano gratuito.

Não é necessário contratar um plano pago. Para evitar interferências em ambientes corporativos, recomenda-se utilizar uma instância própria para a experimentação.

## 3. Importe o modelo

1. Na instância de destino, clique no ícone de engrenagem, no canto superior direito, para acessar a administração do Confluence.
2. No menu lateral, localize **Gestão de dados** (*Data management*), dentro de **Configurações** (*Settings*).
3. Selecione **Importar espaços** (*Import spaces*).
4. Selecione o arquivo `modelo-documentacao.zip` baixado na etapa 1.
5. Clique em **Importar** (*Import*) e aguarde a conclusão do processo.

> **Importante:** a importação exige privilégios de administrador do site. Não é necessário criar um espaço manualmente antes de importar o arquivo.

## 4. Acesse o modelo importado

1. No menu lateral, acesse **Espaços → Ver todos os espaços** (*Spaces → View all spaces*).
2. Localize o espaço importado, identificado pela chave `EMDDDP`.
3. Abra a página principal do modelo de documentação e explore suas páginas filhas.

O modelo está pronto para ser utilizado. Para participar da pesquisa, realize uma tarefa de desenvolvimento de software com auxílio de um LLM e documente as informações pertinentes à tarefa utilizando os campos e a sequência de prompts do modelo.

## Caso ocorra algum problema

- **A opção de importação não aparece:** verifique se possui privilégios de administrador do site.
- **Erro ao carregar o arquivo:** confirme que selecionou o ZIP original, sem extrair seu conteúdo. Tente atualizar a página e repetir a operação.
- **Erro de chave de espaço duplicada (`EMDDDP`):** verifique se o modelo já foi importado. O Confluence não sobrescreve espaços existentes com a mesma chave. Se necessário, utilize outra instância.

Os nomes e a localização de alguns menus podem variar conforme o idioma e a versão da interface do Confluence.

## Referência

- [Atlassian - Import a Confluence Cloud space](https://support.atlassian.com/confluence-cloud/docs/import-a-confluence-cloud-space/)

---

[Voltar à página inicial do repositório](../README.md)
