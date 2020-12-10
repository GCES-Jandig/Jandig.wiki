# Histórico de Revisão

|Data|Versão|Descrição|Autor|
|---|---|---|---|
| 12/11  | 1.0  | Criação da página e adição da tabela de sprint review  | Shayane Alcântara|
| 06/12  | 1.1  | Adição de elementos detalhados sobre a sprint em questão  | Matheus Blanco  |
| 10/12| 1.2 | Arrumando formatação |Matheus Blanco|


# Review da Sprint 4

## Duração da sprint
- Data de início: 30/10/2020
- Data de término: 12/11/2020

| Issue | Título | Responsáveis | Dificuldade | Priorização | Status |
|-|-|-|-|-|-|
|[#346](https://github.com/memeLab/Jandig/issues/346)|Create high-fidelity prototype	|Blanco & Ivan	|Média	|Alta	|Mudanças solicitadas no PR|
|[#249](https://github.com/memeLab/Jandig/issues/249)|Simplify marker upload	|Blanco & Saleh	|Alta	|Alta	|Dívida técnica|
|[#351](https://github.com/memeLab/Jandig/issues/351)|Block the editing of markers and objects used by other people's exhibit or artworks	|Ivan & Shayane	|Média	|Alta	|Finalizada|
|[#242](https://github.com/memeLab/Jandig/issues/242)|Wrong link to download Object	|Emanuel & Saleh	|Média	|Alta	|Finalizada|
|[#322](https://github.com/memeLab/Jandig/issues/322)|Adjust scale changing values	|Victor & Shayane	|Baixa	|Alta	|Finalizada|

## Participantes
* Victor Gomide
* Matheus Blanco
* Saleh Kader
* Shayane Alcântara
* Emanuel Barroso
* Ivan Dobbin

## Ata: 
### Relatos da Sprint Review

#### Planning
- Para essa sprint, planejamos de dívidas técnicas e bugs. Na sprint passada algumas issues de dificuldade mais alta e issues que requeriam uma grande quantidade de trabalho foram priorizadas, as quais não puderam ser concluídas a tempo. Por serem issues de alta prioridade, as mesmas continuaram na sprint atual (issue de simplificar upload de marcador e issue de protótipo de alta fidelidade). 
- Durante a sprint passada, Emanuel encontrou uma issue de interesse dos metacoaches, a de tirar um screenshot da câmera da exibição. Ele então tentou resolver a issue, entretanto encontrou dificuldades com a implementação da mesma. Na reunião conversamos se deveríamos continuar com a issue das capturas de tela, considerando os avanços que o Emanuel teve, ele não soube dizer se as dificuldades são pessoais ou da ferramenta escolhida. Um dos problemas relatados foi o de importação de scripts no jinja, o qual foi compartilhado por Matheus e Saleh, em sua issue de simplificação de marcador. De acordo com Emanuel, os principais avanços na issue foram descobrir que ela é possível de ser implementada (há algum tempo atrás não era) e ideias de meios para se fazer isso. Victor sugeriu que não tratemos a issue como iniciada, mas sim como pré-iniciada. Emanuel fez alguns estudos e pesquisas, testou algumas ferramentas, mas não tentou implementar a issue de fato, e o time concordou. Ele irá comentar na issue explicando o que pôde concluir dos seus estudos, de modo a ser útil para quem tente implementá-la no futuro;

- Fizemos ajustes ao roadmap, onde Victor levantou alguns insights a serem considerados na adaptação do Roadmap:
1. É obrigatório para os professores que a próxima Sprint seja focada em Clean Code e/ou SOLID;
2. Os meta-coaches sugeriram algumas issues de Clean Code na nossa última conversa;
3. Trabalhando na issue de escala, ele e Shayane encontraram diversos trechos de código que podem ser melhorados;
4. Na apresentação de hoje, a professora Carla sugeriu que levantemos uma issue ligada à comentários de código;
5. Nas próximas semanas teremos um trabalho individual em GCES, o que irá reduzir nosso tempo disponível;
6. Precisamos criar alguma issue que melhore a usabilidade do app (com base no Protótipo de Alta Fidelidade).

- Dotado dessas informações, o time adaptou o Roadmap no Miro e definimos a data de fechamento da última Sprint como 06/12/2020, de modo a termos tempo para elaborar a apresentação final. Com o Roadmap concluído, só precisamos definir a dificuldade e prioridade das issues, e então atribuí-las aos membros do time.

#### Desenvolvimento
Sobre as issues, as duplas mudaram um pouco e o time tentou uma mecânica de cada pessoa ter uma ou duas duplas diferentes. Sendo assim, de acordo com as issues:
- Matheus e Ivan fizeram as alterações finais no protótipo e adicionaram todas as páginas pendentes. O mesmo ainda não foi aceito pelos metacoaches que requisitaram mudanças a serem feitas.
- Matheus e Saleh continuaram na issue de simplificação de marcador e conseguiram avançar a ponto de entender o real problema da issue. Entretanto, não conseguiram terminar a mesma pois descobriram que o problema persistia na biblioteca de criação de marcadores AR de um dos metacoaches, o que dificultou o trabalho.
- Ivan e Shayane fizeram a issue de bloquear a edição de marcadores e objetos que estão sendo utilizados e a concluíram.
- Emanuel e Saleh finalizaram a issue de arrumar o link que levaria ao download de um Objeto da plataforma.
- E Victor e Shayane finalizaram a issue de arrumar os valores de escala na criação de um objeto.

#### Review
A issues de protótipo de alta fidelidade não foi terminada por possuir mudanças solicitadas no PR. A issue de simplificação de upload de marcador mais uma vez ficou como dívida técnica. As outras issues foram finalizadas.