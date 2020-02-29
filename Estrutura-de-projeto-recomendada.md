# Estrutura de projeto recomendada

Cada Módulo pode ter várias páginas com seus respectivos controllers, repositories, services, stores ou blocs, o importante é pensar no escopo total de sua feature e ter tudo dentro de um módulo só.

Hoje recomendamos o uso do MobX como sua gerência de estado, não só por conta da facilidade dos Stores mas também para usar a sua estrutura reativa também nos controllers e assim conectar os Stores e passar a informação limpa para a view.

Com isso temos uma estrutura de arquivos semelhante a isso:

![](https://miro.medium.com/max/363/0*cLHCZJN0AeU0_KAA.png)

## Módulo

Por padrão, um módulo deve ter 3 arquivos, um controller, uma view (page ou widget) e um arquivo para seu módulo (ChildModule).

## Pages

Um Módulo pode ter várias pages e cada page pode ter ou não um controller.

Considera-se uma page um widget stateful que contempla a tela inteira da navegação.

_exemplo de arquivos:_

**home_page.dart**
**home_controller.dart**

Você pode usar o ModularState no lugar de State na sua página para recuperar automaticamente o controller da página.

![](https://miro.medium.com/max/825/1*WyIMhOEYftBA8UHlHWo6sQ.png)

Usando o ModularState você ganha a váriavel controller que é a injeção do controle da página. Vale ressaltar que o ModularState destroi o controller quando a página é destruida. Esse comportamento existe para tornar a view e o controller um mesmo componente aproveitando as injeções.

## Widgets

São componentes que representam um bloco da Page. Geralmente são stateless e podem ou não ter um controller.

## Repository

São objetos responsáveis por executarem conexões com APIs e devem ser injetadas nos controllers ou stores. Não é bom que um controller execute uma regra que acesse a internet ou componente interno como um banco de dados, para isso use Repository ou Services.

## Services

Usado para intermediar uma conexão com componentes ou hardwares como por exemplo, Bluetooth, banco de dados, GPS, etc…

## Models

Sempre que você pensar em manipulação de dados, pense em model. Ele é **responsável ** pela **leitura** e **escrita ** de **dados**, e também de suas **validações**.

## Automatizando

Agora que temos uma estrutura de projetos bem definida, testável e escalável, podemos pensar em automatizar alguns desses processos. Para isso usamos uma CLI chama Slidy, responsável por gerar templates com essa estrutura.

Para instalar e usar o Slidy [acesse esse link](https://github.com/Flutterando/slidy).

