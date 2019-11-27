# DFeBR.Net 
### Overview sobre o projeto 

## Oque é o DFeBR.Net? 

O DFeBR.Net é o mais novo framework para a plataforma .NET para emissão e logística de documentos fiscais, inicialmente projetado para atender as demandas de NFe e NFCe. 

## Motivação 

Anteriormente, parte da comunidade .NET fazia uso do Zeus Framework para fazer tal feito, porém, com o tempo, uma mudança de interesses por parte dos mantenedores do projeto (Zeus) levou a uma insatisfação dos desenvolvedores, por ferir o espírito “Open-Source”. Com medo de uma eminente mudança drástica dos rumos do projeto e devido ao mesmo estar concentrado nas mãos de poucos mantenedores, cujo o projeto era altamente controlado pelos mesmos e demonstrando forte resistência à contribuições, um grupo seleto de desenvolvedores criou então um Fork do projeto original. 

Com o intuito de tornar possível a compatibilidade do framework com o .NET Core, o grupo aplicou mudanças severas na arquitetura do projeto original, com refatorações e melhorias internas e externas ao framework, e hoje, temos uma tecnologia mais enxuta, confiável, segura e verdadeiramente aberta a comunidade, para que qualquer um possa fazer suas contribuições e submeter seus “Pull-Requests”.  

Os códigos passarão por uma breve análise dos membros do projeto e aprovação ou reprovação por parte dos mesmos. 

## Evolução e tecnologias 

Dentre os maiores feitos com o novo Framework, está a compatibilidade tanto com o .NET 4.x e com o recente .NET Core, através do .NET Standard 2. 

Também foi introduzido um novo conceito para construção de objetos de documentos fiscais, com o funcionamento de uma camada intermediária denominada de “Builder” (que inclusive segue o Design Pattern do mesmo nome). 

A camada de serviços, denominada de “Core-Framework” também está completamente renovada, com aplicação de design patterns que tornam a operação mais segura e escalável. 

Outro ponto que achamos importante para o desenvolvedor é a capacidade de expansão e extenção do framework. Hoje, tanto as camadas de “Suporte” quanto “Core-Framework” podem ser extendidas gerando zero impacto (ou o menor possível) no funcionamento do mesmo. Isso garante que a manutenção do framework seja fácil e também a transição das versões dos documentos fiscais seja muito menos dolorosa por parte dos desenvolvedores-usuários. 

## Principais mantenedores 

O novo projeto conta com uma equipe seleta de experientes desenvolvedores da plataforma .NET, pessoas com alta carga de conhecimento e extremamente capacitados para entregar a comunidade a melhor solução possível para facilitar o árduo trabalho de emissão de documentos fiscais. 

A equipe está organizada por áreas de projeto, cujo elas são: 

> “Core-Framework” - Camada de mais baixo nível do projeto, responsável por de fato fazer todo o processo de transmissão de documentos e manipulação de XML’s 

> “Support-Layers” - Camada de mais alto nível do projeto, responsável por interagir direta/indiretamente com o desenvolvedor-usuário, afim de garantir que todas as informações que chegarem no “Core-Framework” estejam devidamente tratadas e válidas. 

> “Code Revisor” - Membros do projeto responsáveis pela revisão de código enviado pela comunidade a fim de contribuir com o projeto. 

> “Suporte Fiscal e Regras de Negócio” - Membros do projeto responsáveis por estar antenados as legislações fiscais e orquestrar a correta implementação das evoluções mais recentes estabelecidas pelas Sefaz’es. 

Os membros são: 

* **Eduardo Moreira   “Core-Framework”**
* **Henrique Felipe   “Core-Framework”**
* **Leo Vitor Sousa   “Support-Layers”**
* **Marco P. Viana    “Suporte Fiscal e Regras de Negócio”** 
* **Paulo Cesar Filho “Code Revisor, Core-Framework, Support-Layers"**
* **Ricardo I.T.S.A   “Support-Layers”**
* **Rodrigo Navas 	  “Core-Framework”**
* **Valnei Batista    “Core-Framework”**
* **Vigo Marcelo	  “Support-Layers, Core-Framework"**
* **Marcos Vinícius   “Support-Layers”**

## Como posso contribuir? 

O novo DFeBR.Net é totalmente aberto a sugestões e contribuições da comunidade, e ficaremos extremamente felizes com sua contribuição ou até mesmo feedbacks. 

Caso queira contribuir com código, o github do projeto é https://github.com/dfebr/dfebr-net 

Seus “Pull-Requests” serão analisados pelos “Code-Revisors” do projeto, e então poderão ser aprovados ou reprovados. Caso seu código seja reprovado, não se preocupe, o membro irá lhe retornar o contato (email ou Skype) descrevendo os motivos que levaram a reprovação. 

Caso queira deixar um feedback ou solicitar ajuda/suporte quanto ao uso do framework, você pode abrir “Issues” github do projeto, ou entrar em contato com os membros mantenedores mencionados anteriormente. 

## Como posso obter suporte? 

Até a presente data, o framework terá documentação em arquivos, disponíveis no Github, e em grupos de Skype onde os mantenedores são facilmente contatados. 
Futuramente, pode ser que o mesmo seja suportado pelo Sac-Fiscal. 

## Posso obter lucros com o framework? 

Você pode redistribuir o framework embarcado-o em seu software oficial, vendido aos seus clientes finais. 
Você pode se especializar no framework e vender consultorias a fins de instruir outros desenvolvedores a usa-lo. 
Você pode criar cursos e vendê-los para pessoas que tenham interesse em adquirir seus materiais.

**VOCÊ NÃO PODE VENDER O FRAMEWORK, COBRAR PELO USO OU REDISTRIBUI-LO DIRETAMENTE COM FINS LUCRATIVOS.**

## Como posso evitar ser vítima de uma fraude? 

Emissão de documentos fiscais é algo extremamente sério e pode acarretar danos imensuráveis ao desenvolvedor e cliente final, portanto, utilize somente os binários do framework disponível no NUGET ou crie sua própria compilação baseada no codigo fonte OFICIAL do Github. Não utilize compilações feitas por terceiros nem redistribua customizações feitas por você a terceiros. 