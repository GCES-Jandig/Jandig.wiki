# Histórico de Revisão

|Data|Versão|Descrição|Autor|
|---|---|---|---|
| 07/12  | 1.0  | Criação da página e adição de elementos detalhados sobre a sprint em questão  | Matheus Blanco |

# Review da Sprint 6

## Duração da sprint
- Data de início: 26/11/2020
- Data de término: 06/12/2020

| Issue | Título | Responsáveis | Dificuldade | Priorização | Status |
|-|-|-|-|-|-|
|[#346](https://github.com/memeLab/Jandig/issues/346)|Create high-fidelity prototype	|Blanco	|Média	|Alta	|Mudanças solicitadas no PR|
|[#249](https://github.com/memeLab/Jandig/issues/249)|Simplify marker upload	|  Saleh & Ivan 	|Alta	|Alta	|Dívida técnica|
|[#353](https://github.com/memeLab/Jandig/issues/353)|Structure "core" and "users" apps semantically	|Saleh, Ivan & Emanuel	|Alt\	|Baixa	|Dívida Técnica|
|[#11](https://github.com/pablodiegoss/pymarker/issues/11)|Image with transparent background, generates the wrong marker.	|Ivan & Saleh	|Alta	|Alta	|Finalizada|
|[#368](https://github.com/memeLab/Jandig/issues/368)|Scale form won't accept commas	|Victor & Shayane	|Média	|Alta	|Dívida técnica|

## Participantes
* Victor Gomide
* Matheus Blanco
* Saleh Kader
* Shayane Alcântara
* Emanuel Barroso
* Ivan Dobbin

## Ata: 
### Relatos da Sprint Review
- Victor & Shayane começaram com a issue planejada para a Sprint (“Index Error after user inserts scale value with a comma”), a qual se mostrou mais complicada do que parecia. A dupla pensou em diferentes implementações possíveis, priorizaram, tentaram algumas mas não conseguiram ir longe, portanto, decidiram pegar uma outra issue sugerida pelo metacoach (“Creating exhibit with repeated name crashes the frontend.”).
   - Tiveram uma experiência parecida: muito esforço, pesquisa e tentativas frustradas. Sendo assim, não concluíram nenhuma das issues no fim. 
Acreditam que, se tivessem um conhecimento prévio maior, conseguiriam resolver facilmente.

- Blanco ficou responsável pela issue do protótipo de alta fidelidade, a qual levou menos tempo e esforço que o esperado. Mas para ser concluída necessita da revisão dos mantenedores, porém isso pode demorar um pouco, visto que o Pixel teve alguns problemas de saúde. Acabou usando o tempo livre para preencher a Wiki do grupo no GitHub com documentos e anotações.

- Ivan, Saleh e Emanuel terminaram 2 das issues as quais ficaram responsáveis e já submeteram os PRs. Essas foram relativamente tranquilas, entretanto, acabaram por perceber outras issues a partir delas.
   - Na issue de “Structure core and users app semantically” tiveram várias dificuldades com as migrations, vão conversar com os meta-coaches para melhorar essa questão.
   - Na issue "Image with transparent background, generates the wrong marker", tiveram um problema com imagens de fundo transparente, o sistema preenchia com preto por padrão, fizeram um tratamento interno para preencher com a cor branca.
   - Na issue “simplify marker upload” não conseguiram terminar, pois ainda precisam que a issue da biblioteca seja finalizada e merjada.
   - Decidiram abrir um PR para a issue inacabada, explicando a situação, de modo a expôr o trabalho realizado para a disciplina.

- Emanuel trouxe a questão do trabalho feito anteriormente por ele e pelo Blanco para a issue de estruturar models em uma outra branch, e o time discutiu e concordou que o melhor seria manter essa branch e conversar com os professores para que esse esforço seja contabilizado para a nota individual.

- Quanto ao planejamento do vídeo, foi decidido que seguiremos uma estrutura de linha do tempo, onde contaremos tudo o que aconteceu desde o início do semestre, Sprint a Sprint, issue a issue. No final, falaremos de tudo o que faltou, como por exemplo dificuldades gerais do semestre. O vídeo será gravado no horário da aula amanhã (terça-feira, 08/12/2020), por meio do Teams, e até lá, Victor estará responsável pela construção do roteiro, com a ajuda de todo o grupo (documento compartilhado no Drive). Após a gravação, Victor e Emanuel farão a edição e envio do vídeo.
