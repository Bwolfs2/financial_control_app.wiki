# Conhecendo o Modular

Já fiz vários vídeos sobre o Modular, mas nunca tinha explicado minhas motivações e posso dizer que até existe outras mas nada supera a de organizar a estrutura do Projeto.

O Flutter Modular trabalha com Injeção de Dependências e Rotas dinâmicas em cada Módulo do seu projeto, ou seja, você pode criar sessões responsáveis por uma determinada feature e colocar apenas as injeções e rotas que irá usar nessa sessão/módulo. Por exemplo, você tem um módulo de login, esse módulo pode contar alguns controllers ou blocs e as telas responsáveis por fazer o login acontecer como uma tela de cadastro de usuário, outra de login por telefone e por ai vai. A grande vantagem é que você pode ter vários módulos em paralelo a esse e assim trabalhar com sua equipe sem se preocupar com conflitos, além que se você quiser fazer uma manutenção na tela de login, logo saberá onde encontra-lo (no módulo de login). Isso deixa tudo mais legível quando seu projeto estiver escalando, e também você ganha reaproveitamento de código a nível modular, ou seja, para que esse módulo funcione em outra aplicação basta copiar a pasta e colar no outro projeto.

Além disso, cada injeção (que vou chamar de Bind) são destruidos quando você sai do módulo, ou seja, quando não tiver mais nenhuma tela referente aquele módulo aberta ele será destruido.
Com isso você não fica com Singletons na sua memória o tempo todo e também só usa o que for necessário para que seu sistema funcione.
