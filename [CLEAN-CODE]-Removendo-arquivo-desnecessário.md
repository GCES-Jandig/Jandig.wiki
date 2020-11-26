# Histórico de Versão
|Versão|Descrição|Autor|Data|
|------|---------|-----|----|
|1.0|Criação da página|Victor Gomide|26/11/2020|

# Contexto
Reparei que haviam 2 arquivos com nomes similares em uma pasta do projeto, "community.jinja2" e "community2.jinja2". Porém o segundo era basicamente uma página estática composta por textos "Lorem ipsum", então imaginei que ele provavelmente não era utilizado em nenhum lugar do código. Após uma pesquisa rápida (por meio do Visual Studio Code) em todos os arquivos, constatei que realmente não era.

![](images/clean_code_remove_file.png)

# Princípio do Clean Code utilizado
Princípio **"Regra dos Escoteiros"**, que sugere que o desenvolvedor sempre deixe o código mais limpo que o encontrou. Talvez o **DRY (Don't Repeat Yourself)** também possa ser aplicado.

# Solução
Criei uma nova branch, removi o arquivo e tentei rodar o projeto. O projeto rodou sem qualquer problema, o que só confirmou que se tratava de um arquivo inutilizado.