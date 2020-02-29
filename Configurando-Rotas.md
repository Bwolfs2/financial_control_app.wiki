# Configurando Rotas

Chegamos a um tópico importante.
Com a adoção do Flutter Web, o desenvolvedor Flutter tem que pensar que seu aplicativo irá funcionar na web,o que torna mais fácil trabalhar com rotas nomeadas, pois podemos modificar a url no navegador para acessar alguma outra tela. isso abre possibilidade pra SEO e Direct Links, por isso decidimos adotar ROTAS NOMEADAS como um padrão para os projetos.

Você tem dois tipos de rotas, as filhas e a concatenação de módulos.

```dart
@override
  List<Router> get routers => [
      Router("/", child: (_, args) => HomePage()),
      Router("/login", child: (_, args) => LoginPage()),
  ];
```

No exemplo acima vemos duas rotas filhas que ao serem acessadas exibem as respectivas páginas.
Na função anônima do child temos como parametro o context e o objeto args.

Podemos utilizar o args para recuperar um parametro passado por url dinamicamente:

```dart
Router("/product/:id", child: (_, args) => Product(id: args.params['id'])),
```

Nesse exemplo, passamos uma rota com valor dinâmico chamado :id, e recuperamos na página com **args.params['id'];**

O args também pode receber objetos inteiros passado pelo parâmetro arguments do Navigator:

```dart
Modular.to.pushNamed('/product', arguments: ProductModel());
```

recebendo na rota

```dart
Router("/product", child: (_, args) => Product(model: args.data)),
```

Até o momento essas são todas as armas do Modular e agora podemos pensar na estrutura do projeto em sí.