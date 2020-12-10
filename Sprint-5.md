# Histórico de Revisão

|Data|Versão|Descrição|Autor|
|---|---|---|---|
| 06/12  | 1.1  | Adição de elementos detalhados sobre a sprint em questão  | Matheus Blanco  |
| 07/12  | 1.2  | Detalhamento sobre a parte de refatoração do Saleh Kader  | Saleh Kader |
| 07/12  | 1.3  | Adição das justificativas e partes do código alteradas    | Shayane Alcântara |
| 08/12  | 1.4  | Adição das justificativas e partes do código alteradas nas issues de clean e solid    | Ivan Dobbin |
|10/12|1.5| Ajustando a formatação| Matheus Blanco|

# Review da Sprint 5

## Duração da sprint
- Data de início: 13/11/2020
- Data de término: 26/11/2020

| Issue | Título | Responsáveis | Dificuldade | Priorização | Status |
|-|-|-|-|-|-|
|[#353](https://github.com/memeLab/Jandig/issues/353)| [Clean Code] Structure "core" and "users" apps semantically	|Saleh , Ivan,Emanuel & Blanco	|Alta	|Baixa	|Dívida técnica|
|[#357](https://github.com/memeLab/Jandig/issues/357)|[SOLID & Clean Code] Redução de código get_marker e get_augmented	|Blanco	|Média	|Baixa	|Finalizada|
|[#356](https://github.com/memeLab/Jandig/issues/356)|[SOLID & Clean Code] Abstração edit object	|Blanco	|Média	|Baixa	|Finalizada|
|[#362](https://github.com/memeLab/Jandig/issues/362)|[Clean Code] Remove "community2.jinja2" file	|Victor	|Baixa	|Baixa	|Finalizada|
|[#354](https://github.com/memeLab/Jandig/issues/354)|[Clean Code] Remove Artwork2 class	|Shayane	|Média	|Baixa	|Finalizada|
||[SOLID & Clean Code] Refactor artwork-create jinja2 template	|Shayane	|Média	|Baixa	|Dívida técnica|
|[#365](https://github.com/memeLab/Jandig/issues/365)|[SOLID & Clean Code] Refactor recover password method	|Saleh	|Média	|Baixa	|Finalizada|
|[#358](https://github.com/memeLab/Jandig/issues/358)|[SOLID & Clean Code] item-list	|Ivan	|Média	|Baixa	|Finalizada|
|[#360](https://github.com/memeLab/Jandig/issues/360)|[SOLID & Clean Code] refact delete content	|Ivan	|Média	|Baixa	|Dívida técnica|

## Participantes
* Victor Gomide
* Saleh Kader
* Shayane Alcântara
* Emanuel Barroso
* Ivan Dobbin

## Ata
### Relatos da Sprint review:
#### Planning
- Para essa sprint foram priorizadas issues de CleanCode e SOLID, algumas delas requisitadas pelos metacoaches. O planning desta sprint foi reajustado após a aula seguinte da matéria, quando descobrimos que na verdade era para ser um trabalho individual e não de pareamento, como pensávamos anteriormente. 
- Assim, a Shayane e o Emanuel, que já estavam trabalhando em suas issues decidiram continuar com elas, sendo que as mesmas se encaixavam nos parâmetros pedidos pelos professores, e deveriam achar mais uma issue que fosse de CleanCode ou SOLID, dependendo do assunto que a anterior cobrisse. 
- O resto do grupo deveria ir atrás de suas issues de CleanCode e SOLID.

#### Review

- Após a Review, Emanuel citou os problemas que encontrou enquanto trabalhava na issue #353 (Structure "core" and "users" apps semantically) e solicitou que continuasse trabalhando na issue durante a Sprint de dívidas técnicas, porém com alguém que entendesse bem do código. Foi sugerido pelo Victor o Saleh, mas lembrou que ele já estaria com uma issue complicada nessa Sprint. Em contrapartida, Saleh sugeriu um super pareamento para essa issue, a qual o time concordou, e Ivan também optou por parear com Saleh em suas outras 2 issues.

- Foi relatado que Emanuel estava pareando com o Blanco para a issue de estruturação das models. Entretanto, foi decidido pelos dois que o Emanuel continuaria com essa issue sozinho, por ter trabalhado e se esforçado mais nela, a fim de facilitar sua contabilizaçao de commits. O Blanco, no caso, foi atrás de suas próprias issues de CleanCode e SOLID.

- Blanco não pôde participar, mas solicitou antecipadamente a issue do Protótipo de Alta Fidelidade.

- Victor e Shayane decidiram criar uma issue para resolver um problema grave encontrado enquanto trabalhavam na issue da escala.
- Victor também deve trabalhar na construção de um Wiki bem documentada para a nossa apresentação final.

- Pelo fato de ter sido uma sprint mais individual, cada membro do grupo relatou seu progresso com suas issues de CleanCode e SOLID nos textos abaixo:

## Descrições de Trabalhos Individuais de CleanCode/SOLID

### Emanuel Holanda
![foto antes da mudança na model](https://user-images.githubusercontent.com/31634620/101412939-317cb780-38c2-11eb-9542-ea66f09199f1.png)
como podemos perceber a classe ficou bastante inchada devido aos método de listar e de contar objetos que derivam de objeto,por isso mesmo sendo desaconselhável tirar métodos set e get das  models e preferível tirar para que elas fiquem mais focadas principio da responsabilidade única do clean code.    

![foto do antes da refatoração na view parte de clean code](https://user-images.githubusercontent.com/31634620/101414190-64c04600-38c4-11eb-87bd-5ae72aa9ee8a.png).

No entanto só tirar os métodos da  model e diminuir com isso suas responsabilidades não basta para que o código não piore em  aspecto de desempenho e mesmo em aspecto de limpeza foi preciso refatorar o método  acima , de modo a diminuir a  cadeia de if e else, um dos princípios do clean code pois , além de facilitar a leitura  facilita também os testes de futuras modificações no código. 
Outras mudanças também foram implementadas no código mas são menos proeminentes como a a mudança dos imports para cima do arquivo consegui-se retirar muitos dos imports de dentro dos  métodos ,mas não todos já que muitos vezes essa estratégia e utilizada para se fugir da dependencia circular. Outra coisa que tentou-se foi passar  uma variável para Entry.objects.filter(String=self) no sentido de  não repetir códigos , contudo este método requer a passagem de strings diretamente como primeiro argumento causando a replicação de código.  
   ![foto depois das mudanças da classe objeto ](https://user-images.githubusercontent.com/31634620/101415458-b8cc2a00-38c6-11eb-8b21-397b3e540f58.png)
Foto depois da aplicação do solid.  


colocar foto  da refatoração do método delete . 

Além da classe objeto as classes marcador, Marker, Artwrok , Obra támbem foram refatoradas , contudo com menores impactos.

A retirada dos metodos das models gerou tres novas classes calcObject, calcobjeto; calcmarker, calcmarcador ,e calcartwork , calcula obra,  só para exemplificar segue abaixo calcobjeto.
 
 colocar  foto do calculate object.  
O grosso do tempo das duas semanas contudo  foi gasto na issue de  migrar models de aplicativo que  nesta tentativa tentativa não teve êxito.


### Ivan Dobbin
#### item-list
Por causa de outras issues acabei olhando este código muitas vezes e percebi a dificuldade de entender o que estava acontecendo. Sendo assim
tentei seguir os princípios de clean clode ao criar variáveis jinja2 que contêm nomes explicativos, para que o leitor consiga compreender o que fazem as diferentes partes do código que será mostrado nas imagens logo abaixo. Utilizei também de comentários para indicar pro leitor a região da declaração das variavéis.
#### Before
![Ivan_BeforeClean_itemlist](https://user-images.githubusercontent.com/42387797/100386322-cd294080-3003-11eb-9f94-c5fd58ab6245.png)
#### After
![Ivan_AfterClean_itemlist](https://user-images.githubusercontent.com/42387797/100386338-d4504e80-3003-11eb-99af-0a9870faa9c1.png)
Perceba que no after após a declaração de variáveis, ficou muito mais fácil saber o que está acontecendo em cada parte.

#### refact delete content
Nesta issue a ideia era seguir o principio da responsabilidade única do solid. Percebi que havia apenas um delete content para usuários normais e para moderadores, e isto fazia com que a quantidade de ifs crescesse. Assim decidi que seria melhor a separação em 2 métodos diferentes. 
#### Before
![Ivan_BeforeSolid_deleteContent](https://user-images.githubusercontent.com/42387797/100386247-9a7f4800-3003-11eb-867c-9463b911da26.png)
#### After
![Ivan_AfterSolid_deletContent](https://user-images.githubusercontent.com/42387797/100386258-a1a65600-3003-11eb-9c04-a0b98727c221.png)


### Matheus Blanco
#### Edit_Object
Uma oportunidade de refatoração do código do Jandig seguindo os preceitos de SOLID e CleanCode foi no método `edit_object`, presente no arquivo `users/views.py`. Como está no projeto atualmente, o método `edit_object` é utilizado pelo Jandig na edição dos objetos existentes na conta de um usuário. Apesar de não ser o tipo de código que estava repetido, nota-se ao olhar para o mesmo que não existe um mesmo método para a edição de marcadores, e a partir daí identifica-se uma oportunidade. Caso os criadores do Jandig implementassem a edição de marcadores num futuro próximo, ela acabaria sendo um código replicado, sendo sua única diferença em relação ao anterior os parâmetros da model passada. Dessa forma, a solução de SOLID encontrada foi a de criar um método base, a partir do `edit_object`, que poderia servir tanto para o método atual quanto para o futuro e possível método. Criou-se então o método `edit_elements`, que o qual poderia ser chamado pelos dois métodos e não precisaria sofrer nenhuma alteração em sua escrita para tal. Abaixo seguem prints de código demonstrando o antes e o depois:

Antes
![Antes](https://user-images.githubusercontent.com/37380789/100386080-2f357600-3003-11eb-8061-3fa5ef54a022.png) 

Depois
![Depois](https://user-images.githubusercontent.com/37380789/100386114-45dbcd00-3003-11eb-9e6b-da5f8cf848c4.png)

#### Get_augmented e get_marker
Uma outra oportunidade foi identificada em dois trechos de código que faziam a mesma função para duas models diferentes, iguais em sintaxe e funcionalidade. O `get_augmented` e o `get_marker` são dois métodos utilizados pela criação e edição de artworks para pegar os marcadores e objetos presentes no banco de dados, e na própria artwork no caso da edição. Entretanto, como pode ser visto no arquivo `users/views.py`, os dois trechos são iguais, fato que vai contra o princípio Don't Repeat Yourself (D.R.Y) de CleanCode, o qual fala sobre evitar a repetição de código o máximo possível. A solução encontrada foi criar um novo método base que pudesse ser chamado pelos dois métodos, a fim de reduzir a quantidade de código duplicado. Abaixo seguem prints do antes e depois do código.

Antes:
![Antes](https://user-images.githubusercontent.com/37380789/100386106-41171900-3003-11eb-90ac-b205b85d79e6.png)

Depois:
![Depois](https://user-images.githubusercontent.com/37380789/100386095-378db100-3003-11eb-8e4a-b3f894303453.png)

#### Prints de antes e depois do código

### Saleh Kader
A oportunidade de refatoração foi feita analisando o método recover_password dentro do projeto.
Esse super método tinha como finalidade renderizar a página de recuperação de senha, gerar uma hash de recuperação de senha,
enviá-la para o usuário por email e buscar e tratar qual usuário é responsável pela ação de recuperação da senha.

Antes:
![Antes](https://i.ibb.co/28J3gj2/Saleh-Antes-Clean-Recover-password.png)

Para a refatoração, foi utilizados princípios de TDD, onde antes de qualquer modificação no código, foram escritos testes unitários para garantir que as modificações feitas não alterassem o comportamento padrão do método ou do projeto.

Teste:
![Testes](https://i.ibb.co/SPqbKpv/Saleh-depois-testes-recover-password.png)

Após isso, buscando adequar o projeto aos princípios do Clean Code e do SOLID, foi iniciado a etapa de refatoração do código, seguindo os seguintes passos:
* Primeiro o método recover_password teve o nome de suas variáveis alteradas, para melhor documentação do código;
* Logo em seguida, o super método foi separado em método menores com responsabilidades únicas;
* Por fim, foram criadas classes que abrigariam os métodos menores em seu corpo, adequando cada método a única responsabilidade da classe;

Apesar da refatoração, o método ainda não é o ideal, tendo em seu corpo variáveis "globais" que prejudicam a legibilidade do código e sua segurança. A remoção dessas variáveis, compreenderia uma etapa de refatoração muito além da atividade solicitada e por isso não foi feita.
Porém, os modificações já melhoraram a legibilidade do método, facilitando em uma manutenção futura.

Depois:
![Depois](https://i.ibb.co/PxGStxC/SOLID.png)

### Shayane Alcântara
A oportunidade de refatoração foi feita analisando principalmente a camada de frontend da aplicação, em específico sobre a entidade "Artwork", com a justificativa de que foi uma dificuldade durante as sprints e é a tecnologia com menos aptidão, logo seria uma tentativa de aprender mais sobre.

#### Artwork2 Class
Aqui o principal problema é a model que não estava sendo utilizada, que além de ter a model em si, continha "imports" no arquivo ```views.py``` e a própria migração. Essa model foi criada no início do desenvolvimento da aplicação (apesar de ter o nome '2'). Em algum momento foi substituída pela outra classe "Artwork" e deixou de ser útil. Abaixo, a figura que ilustra a model de Artwork2:

![Antes](https://i.ibb.co/YRC5ZBD/shay1-antes-model.png)

Buscou-se então os locais onde ela poderia ter dependências e visto que somente nas views continha os imports, foi necessário apenas apagar suas linhas e gerar as migrations relativas a essa mudança, como ilustra a figura a seguir: 

![Depois](https://i.ibb.co/Gp9SSr1/shay1-depois-model.png)

#### Folha de estilo e acessibilidade em artwork-create.jinja
Nesta parte, o principal problema foi questionar a questão de acessibilidade das linhas de código e sua respectiva padronização ou folha de estilo. Por exemplo, há diversas linhas muito longas, ou seja, sem quebra de linha, que dificultam a leitura e a compreensão de forma desnecessária, visto que possui muitas tags. Além de ter que "dar scroll" horizontalmente diversas vezes, o código não seguia padronização de identação e quebras de linha. Foi uma questão pessoal no momento de desenvolver e tentar entender o código. A questão de acessibilidade é ilustrada abaixo: 

![Antes](https://i.ibb.co/ZV8KMJv/Shay2-antes-artwork.png)

Após sugerir as mudanças descritas acima, foram realizadas quebras de linha e correta identação ao decorrer do arquivo ```artwork-create.jinja```, que não afetaram no código em si, apenas em sua estética, que pode facilitar a manutenção e compreensão. A mudança de exemplo ilustrada abaixo:

![Depois](https://i.ibb.co/Xk0sBWt/Shay2-depois-artwork.png)

#### Simplificar e apagar linhas comentadas no artwork-create.jinja

Aqui foi verificado que diversas linhas de código estavam duplicadas e comentadas. Além disso, era apresentado um layout que não estava mais dentro do padrão de identidade visual do Jandig (comportamento que se repetiu em todas as entidades presentes neste arquivo: Object, Marker e Artwork), causando poluição, como ilustra a figura abaixo:

![Antes](https://i.ibb.co/ZJxw4GX/Shay3-antes-artwork-create.png)

Após a exclusão, pode-se perceber que a quantidade de linhas diminuiu bastante, já que as linhas se repetiam e foram apagadas referentes às três entidades presentes neste arquivo.

![Depois](https://i.ibb.co/NSY9xYR/Shay3-depois-artwork-create.png)

#### Função em Javascript

Nesta parte do código, referente aos scripts em Javascript, o problema notório foi a duplicidade de diversas linhas de código, além de códigos comentados de implementações passadas. Como o próprio Jandig possui entidades básicas com atributos relacionados, há muita duplicidade de código. Como exemplo, a figura a seguir ilustra esse comportamento acontecendo com duas entidades (Marker e Object).

![Antes](https://i.ibb.co/Yp34SbB/Shay4-antes-artwork-create.png)

Na tentativa de resolver esse problema, foi criada uma função que pudesse ser aproveitada nos dois blocos de código, logo, pode ser aproveitada nos dois momentos que ocorreram. A figura abaixo ilustra a resolução:

![Depois](https://i.ibb.co/10W13Cs/Shay4-depois-Artwork-create.png)


### Victor Gomide
#### Contexto
Reparei que haviam 2 arquivos com nomes similares em uma pasta do projeto, "community.jinja2" e "community2.jinja2". Porém o segundo era basicamente uma página estática composta por textos "Lorem ipsum", então imaginei que ele provavelmente não era utilizado em nenhum lugar do código. Após uma pesquisa rápida (por meio do Visual Studio Code) em todos os arquivos, constatei que realmente não era.

![](images/clean_code_remove_file.png)

#### Princípio do Clean Code utilizado
Princípio **"Regra dos Escoteiros"**, que sugere que o desenvolvedor sempre deixe o código mais limpo que o encontrou. Talvez o **DRY (Don't Repeat Yourself)** também possa ser aplicado.

#### Solução
Criei uma nova branch, removi o arquivo e tentei rodar o projeto. O projeto rodou sem qualquer problema, o que só confirmou que se tratava de um arquivo inutilizado.