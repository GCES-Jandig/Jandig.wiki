# Histórico de Revisão

|Data|Versão|Descrição|Autor|
|---|---|---|---|
| 06/12  | 1.1  | Adição de elementos detalhados sobre a sprint em questão  | Matheus Blanco  |
| 07/12  | 1.2  | Detalhamento sobre a parte de refatoração do Saleh Kader  | Saleh Kader |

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

## Pautas: 
- Review rápida;
- Sprint Planning.

### Ata:
- Após a Review, Emanuel citou os problemas que encontrou enquanto trabalhava na issue #353 (Structure "core" and "users" apps semantically);
- Então solicitou que continuasse trabalhando na issue durante a Sprint de dívidas técnicas, porém com alguém que entendesse bem do código;
- Victor sugeriu o Saleh, mas lembrou que ele já estaria com uma issue complicada nessa Sprint;
- Saleh então sugeriu um super pareamento para essa issue. O time concordou;
- Ivan também optou por parear com Saleh em suas outras 2 issues;
- Blanco não pôde participar, mas solicitou antecipadamente a issue do Protótipo de Alta Fidelidade;
- Victor e Shayane decidiram criar uma issue para resolver um problema grave encontrado enquanto trabalhavam na issue da escala;
- Victor também deve trabalhar na construção de um Wiki bem documentada para a nossa apresentação final.

## Descrições de Trabalhos Individuais de CleanCode/SOLID

### Emanuel Holanda
![foto antes da mudança na model](https://user-images.githubusercontent.com/31634620/101412939-317cb780-38c2-11eb-9542-ea66f09199f1.png)
como podemos perceber a classe ficou bastante inchada devido aos método de listar e de contar objetos que derivam de objeto,por isso mesmo sendo desaconselhável tirar métodos set e get das  models e preferível tirar para que elas fiquem mais focadas principio da responsabilidade única do clean code.    

![foto do antes da refatoração na view parte de clean code](https://user-images.githubusercontent.com/31634620/101414190-64c04600-38c4-11eb-87bd-5ae72aa9ee8a.png).

No entanto só tirar os métodos da  model e diminuir com isso suas responsabilidades não basta para que o código não piore em  aspecto de desempenho e mesmo em aspecto de limpeza foi preciso refatorar o método  acima , de modo a diminuir a  cadeia de if e else, um dos princípios do clean code pois , além de facilitar a leitura  facilita também os testes de futuras modificações no código. 
   ![foto depois das mudanças da classe objeto ](https://user-images.githubusercontent.com/31634620/101415458-b8cc2a00-38c6-11eb-8b21-397b3e540f58.png)
Foto depois da aplicação do solid.  


colocar foto  da refatoração do método delete . 

Além da classe objeto as classes marcador, Marker, Artwrok , Obra támbem foram refatoradas , contudo com menores impactos.
O grosso do tempo das duas semanas contudo  foi gasto na issue de  migrar models de aplicativo que  nesta tentativa tentativa não teve êxito.
   
### Ivan Dobbin

### Matheus Blanco
#### Oportunidades de aplicação de CleanCode e SOLID no Jandig
##### Edit_Object
Uma oportunidade de refatoração do código do Jandig seguindo os preceitos de SOLID e CleanCode foi no método `edit_object`, presente no arquivo `users/views.py`. Como está no projeto atualmente, o método `edit_object` é utilizado pelo Jandig na edição dos objetos existentes na conta de um usuário. Apesar de não ser o tipo de código que estava repetido, nota-se ao olhar para o mesmo que não existe um mesmo método para a edição de marcadores, e a partir daí identifica-se uma oportunidade. Caso os criadores do Jandig implementassem a edição de marcadores num futuro próximo, ela acabaria sendo um código replicado, sendo sua única diferença em relação ao anterior os parâmetros da model passada. Dessa forma, a solução de SOLID encontrada foi a de criar um método base, a partir do `edit_object`, que poderia servir tanto para o método atual quanto para o futuro e possível método. Criou-se então o método `edit_elements`, que o qual poderia ser chamado pelos dois métodos e não precisaria sofrer nenhuma alteração em sua escrita para tal. Abaixo seguem prints de código demonstrando o antes e o depois:

Antes
![Antes](https://user-images.githubusercontent.com/37380789/100386080-2f357600-3003-11eb-8061-3fa5ef54a022.png) 

Depois
![Depois](https://user-images.githubusercontent.com/37380789/100386114-45dbcd00-3003-11eb-9e6b-da5f8cf848c4.png)

##### Get_augmented e get_marker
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

### Victor Gomide