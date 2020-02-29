![](https://miro.medium.com/max/1600/0*sQ8EFKF-NWD_A8Bb.png)

Olá devs,

Sempre gostei dessa pegada "Open Source" ao ponto de publicar tudo o que crio para usar, e isso já me gerou muitas alegrias, inclusive quase perdi um contrato por publicar um certo código na comunidade (eu sempre fui muito retardado).
Foi então que descobri o Flutter ainda Bebê e logo fui sentindo falta de algumas coisas que já era acostumado a usar nos outros frameworks como por exemplo DI(Dependency Inject) e um controle de rotas mais dinâmico.
Quando o BLoC chegou na comunidade, tivemos que trabalhar com o InheritedWidget para prover a class BLoC para toda a aplicação pois usar Singleton estava totalmente fora de cogitação visto os problemas que temos ao adotar essa prática. Hoje eu não vou falar dos males do Singleton no seu uso em excesso, mas só para contextualizar, desprender um código da arvore prejudica os testes, viola o princípio de responsabilidade única pois não tem ciclo de vida e acaba também não tendo as suas dependências expostas, também pode acontecer erros que você nunca vai perceber no inicio do seu aplicativo, mas quando escalar (se conseguir escalar) será seu pior pesadelo, então Singleton foi totalmente descartado para pode acessar um BLoC. (Mas você ainda pode usar seu singleton com cautela).


O InheritedWidget foi utilizado muito no começo para cumprir esse propósito de prover uma classe BloC para toda aplicação, mas poucos conheciam uma forma bacana de implementa-lo, então resolvi criar um BlocProvider genérico, e assim nasce o bloc_pattern, primeiro provedor genérico para o BLoC ou qualquer outra classe.
Depois dele, veio outras soluções com o mesmo objetivo como por exemplo o Provider e outros forks genêricos do bloc_pattern.

Você deve está se perguntando, se o bloc_pattern veio primeiro que o Provider, porque a Google não apoio o package Brasileiro? A aqui começa o momento em que a comunidade Brasileira evoluiu.

Com o uso do bloc_pattern foram descobertos alguns problemas do InheritedWidget mas que não são considerados um problema. Eu já dissertei sobre isso nesse outro [artigo](https://medium.com/flutterando/por-que-eu-n%C3%A3o-uso-o-provider-no-flutter-abfdbcbc979d) onde explico porque fui "contra maré" mesmo tendo sido pioneiro no uso de Provedores Genéricos e não usei o Provider.

Resumindo, precisavamos de outra coisa para fazer uma injeção de dependências, então começamos a usar um conceito de singleton com StatefulWidget e assim conseguimos ter uma injeção independente da árvore de widget porém com um ciclo de vida próprio, dai nasceu uma injeção de dependências que já vamos ver.
Mas porque estou falando do bloc_pattern e não do flutter_modular? Simples, o flutter_modular é na verdade uma atualização do bloc_pattern, desapegando totalmente do nome BLoC e servindo para qualquer coisa que precise de uma injeção de dependências. Porém não se trata apenas de uma mudança de nomes, obviamente todo o Core de injeção de dependências foi reaproveitado, porém havia dois problemas, um problema sérissimo e o outro que está vindo junto com o Flutter Web, são eles: Códigos com Reaproveitamento Modular e ROTAS NOMEADAS!

Nunca falei algo que odeio no Flutter, então aqui vai… Odeio o Sistema de rotas nomeadas do Flutter, acho desorganizado quando o aplicativo cresce, e funcionava mais como um ALIASE para não precisar ficar escrevendo MaterialPageRoute toda vez que precisasse chamar uma nova tela. Porém com a vinda do Flutter Web isso iria ficar pior, pois muitas vezes precisamos de URLs totalmente dinâmicas ou teriamos que sempre usar o Dynamic Links. Uma gambiarra levava a outra então resolvi criar um sistema de Rotas que fosse dinâmico e modular.

A minha visão é que o Flutter foi feito para iniciantes, e assim te entrega um sistema de rotas simples, uma gerência de estado simples e uma estrutura mais simples ainda, porém tudo isso vira uma grande bagunça quando seu aplicativo cresce e esse é o problema seríssimo que destaquei acima, manter a manutenabilidade e reaproveitamente de código e uma estrutura necessária para se trabalhar em equipe sem que seu git fique reclamando de conflitos.

Imagine você criando todo seu projeto com setState e uma estrutura MVC simples, entrega para o seu cliente e ele fica feliz, depois ele pede para você fazer uma alteração e a cada nova feature que você entrega, 2 bugs são gerados e isso vai aumentando com o tempo até que você fica desistimulado a continuar nesse projeto por causa de tanta desorganização que você mesmo causou. Eu digo para você, não existe coisa pior do que trabalhar em um projeto desestruturado.

> Eu digo para você, não existe coisa pior do que trabalhar em um projeto desestruturado.

Eu acredito que já tenha entendido minhas principais motivações em criar um package que ajude principalmente na estrutura do projeto. Então vamos conhecer o Modular.