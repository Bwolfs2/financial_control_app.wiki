# Injeção de Dependências

O Modular foi projetado para trabalhar com sistema de injeção de dependências semelhante aos usados em outros frameworks. O ideal era receber as instâncias diretamente no construtor dos controllers, porém isso demandaria um build_runner, pois o Dart do Flutter não tem Reflections então usamos o objeto Bind para "simular" a injeção diretamente no construtor da Classe.

> Bind((i) => MinhaClasse()),

O Bind tem essa estrutura pois pode receber a injeção durante a chamada da classe e também propociona o "Lazy Loading", ou seja, a classe só é instanciada quando for chamada a primeira vez, após isso ela passa a obedecer certos parametros, que por padrão a torna Singleton durante a vida útil do módulo a qual foi implementada. Veja um exemplo dessa configuração:

```dart
@override
  List<Bind> get binds => [
    Bind((i) => HomeController(repository: i.get<ApiRepository>())),
    Bind((i) => ApiRepository(dio: i.get<Dio>())),
    Bind((i) => Dio()),
  ];
```

Quando o HomeController for chamado, automaticamente receberá o ApiRepositório que por sua vez receberá uma instância do Dio, e assim temos uma cadeira de injeção de dependências totalmente desacoplada uma das outras.
A função anônima que o Bind recebe tem uma parâmetro chamado (i) de Injection, e tem alguns métodos úteis para executar quando a classe for requisitada como por exemplo o i.get(), que busca outras injeções pelo tipo passado no generics <>.
O Injection também tem outra propriedade chamada i.args que server para recuperar o parâmetro passado pela rota/url (iremos ver isso mais a frente).

Para chamar um Bind e trabalhar na sua tela basta usar:

> Modular.get<HomeController>();

Isso executará todas as injeções e trará o objeto já configurado.

## Por que usar injeção de dependências?

Usamos para promover o desacoplamento, como no exemplo acima. Você pode alterar o seu repository apenas substituindo o objeto no construtor do HomeController. Isso para testes unitários é interessante pois podemos mockar um Repository e instanciar nosso construtor do HomeController.

## Configuração de um Bind

Você pode configurar como você quer construir o seu objeto chamado por injeção de dependências, para isso basta usar alguns parametros do Bind.

> Bind((i) => HomeService(), singleton: false)

Desativando o singleton, o HomeService terá uma nova instância a cada chamada do Modular.get.

> Bind((i) => HomeService(), lazy: false)

Por padrão, o modular só instancia um bind quando ele for chamado pela primeira vez, e isso é chamado de lazy. Você pode mudar esse comportamento para que o objeto instancie quando o Módulo for iniciado. Isso é útil se tem um processo independente de uma view e precisa iniciar ele junto com o módulo mesmo quando não for chamado.


