# Dividindo seu projeto em Módulos

O Modular tem 3 tipos de Módulos, o módulo principal, responsável por toda a aplicação, os filhos que serão adicionados ao pai e um terceiro tipo especial para trabalhar com Módulos em Widget caso use BottomNavigatorBar ou Drawer por exemplo.

## **MainModule**
![](https://miro.medium.com/max/950/1*BvLCPqNMX7_YiuPXm-kpFg.png)

O MainModule é simplesmente toda a aplicação. Os Binds e routers funcionaram durante toda a aplicação. Basicamente tudo o que é colocado nos Binds podem ser acessados em qualquer outro módulo. Geralmente usamos essa injeção quando queremos que a Classe seja acessada e qualquer lugar da aplicação.
Esse módulo precisa também de um bootstrap, que no caso seria o Widget principal da aplicação, geralmente o que contem o MaterialApp.
Agora para iniciar a aplicação como um Módulo basta usar no main() o ModularApp.

![](https://miro.medium.com/max/618/1*fuAJ28zQmZdcRxjxU6u5QA.png)

## **ChildModule**
Você pode aninhar outros módulos no MainModule, assim criando uma árvore de Módulos totalmente independentes um do outros, com seus próprios Binds e Routers, por isso chamamos de ChildModule, e ele pode ser filho do MainModule ou até mesmo de outro ChildModule.

![](https://miro.medium.com/max/595/1*yoPcNdNKUn6pzYJonj0CeA.png)

O ChildModule não precisa de um widget principal , ele só conta com o seu Array de Binds e Routers. No momento em que você entra em uma rota de um módulo filho ele se ativa, e quando você sai dessa tela o módulo é destruido.
Para o ChildModule funcionar você tem que adiciona-lo em algum lugar, como por exemplo no AppModule ou em outro módulo nas routers.

> Router('/home', module: HomeModule()),

Se colocar o HomeModule no AppModule com a path '/home', todas as rotas do módulo filho serão concatenadas com '/home'.
Observando o exemplo, se eu quiser acessar a rota barra do módulo filho, uso a path: '/home/'
E se eu precisar acessar o ListWidget então uso: '/home/list'

## **ModuleWidget**

Casos como um TabBar ou Drawe tem uma Navegação independente de Rotas, você pode usar o ModuleWidget para ter uma estrutura modular em um ambiente sem rotas nomeadas.

![](https://miro.medium.com/max/680/1*PLAgHTu9xyLx_19iO-iKqQ.png)

Nesse módulo você tem os Binds e a View que é o Widget principal. Para utilizar esse módulo basta chama-lo como um Widget qualquer.