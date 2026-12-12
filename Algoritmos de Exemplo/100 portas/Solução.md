# Solução do problema das 100 portas em Português Puro

## Objetivo

O problema consiste em determinar quais portas permanecem abertas após 100 passagens por um corredor com 100 portas. Inicialmente, todas estão fechadas. Em cada passagem, o estado de determinadas portas é invertido: portas abertas são fechadas e portas fechadas são abertas.

A primeira passagem altera todas as portas; a segunda altera as portas múltiplas de 2; a terceira, as múltiplas de 3; e assim sucessivamente, até a centésima passagem.

## Estratégia adotada

A solução implementa uma simulação do problema. Em vez de tentar calcular diretamente quais portas permanecerão abertas, o programa reproduz as 100 passagens e mantém o estado de cada porta durante a execução.

Para isso, utiliza uma lista duplamente encadeada de portas. Cada porta possui um sinalizador booleano que representa seu estado:

- `0`: porta fechada;
- `1`: porta aberta.

A lista é criada inicialmente com 100 portas, todas com seus sinalizadores zerados.

## Funcionamento do algoritmo

O programa organiza a solução em rotinas, cada uma responsável por uma operação específica.

### 1. Inicialização e execução

A rotina principal inicializa os componentes e solicita que sejam realizadas 100 passagens pelas portas. Ao término, escreve uma mensagem indicando que o programa foi finalizado e encerra sua execução.

### 2. Simulação das passagens

A rotina responsável pelas passagens recebe a quantidade de vezes que o corredor deverá ser percorrido.

Primeiramente, cria a quantidade correspondente de portas. Em seguida, executa um laço que percorre os números de 1 até 100. Para cada número, chama outra rotina que altera o estado das portas correspondentes àquela passagem.

Depois de concluir todas as passagens, o programa transcreve o estado final das portas e libera a memória utilizada.

### 3. Criação das portas

Cada porta é alocada individualmente e acrescentada à lista duplamente encadeada.

Seu sinalizador é inicialmente zerado, garantindo que todas as portas comecem fechadas.

### 4. Alteração dos estados

Esta é a etapa central da solução.

A rotina recebe dois números: o número da passagem atual e a quantidade total de passagens.

Um contador começa em zero e é incrementado pelo número da passagem a cada repetição. Assim, são obtidos os múltiplos daquele número.

Por exemplo, na quarta passagem, o contador assume os valores 4, 8, 12, 16 e assim sucessivamente.

Para cada valor obtido, o algoritmo localiza a porta correspondente e inverte seu sinalizador. Dessa maneira, somente as portas que devem ser visitadas naquela passagem têm seus estados alterados.

### 5. Localização de uma porta

A localização é realizada percorrendo a lista desde o início, contando suas portas até alcançar a posição solicitada.

Caso o número ultrapasse a quantidade de portas existentes, a rotina retorna sem selecionar uma porta.

### 6. Apresentação do resultado

Após as 100 passagens, o programa percorre novamente a lista.

Para cada porta, verifica se seu sinalizador está ativo. Caso esteja, escreve no terminal o número da porta e informa que ela está aberta.

As portas fechadas são omitidas da saída.

## Resultado e propriedade matemática

Embora o programa simule todas as passagens, o problema também possui uma solução matemática interessante.

Uma porta de número *n* tem seu estado invertido uma vez para cada divisor positivo de *n*. Isso acontece porque ela é visitada precisamente nas passagens cujos números são divisores de sua numeração.

Em geral, os divisores aparecem em pares. Por exemplo, os divisores de 12 são:

**1, 2, 3, 4, 6, 12**

Como há seis divisores, a porta 12 tem seu estado invertido seis vezes e termina fechada.

Entretanto, os números que são quadrados perfeitos possuem uma quantidade ímpar de divisores. Isso acontece porque a raiz quadrada aparece apenas uma vez no conjunto de pares de divisores.

Consequentemente, somente as portas cujos números são quadrados perfeitos permanecem abertas:

**1, 4, 9, 16, 25, 36, 49, 64, 81, 100**

Portanto, ao final da execução, **10 portas permanecem abertas**.

## Considerações sobre a solução

A implementação utiliza recursos básicos de programação estruturada: rotinas, contadores, laços de repetição, condições, listas encadeadas, alocação e liberação de memória.

O algoritmo procura representar diretamente as operações descritas no enunciado, sem depender de fórmulas específicas para antecipar o resultado.

Essa abordagem permite acompanhar a evolução do estado das portas durante a execução e demonstra como um problema aparentemente simples pode ser decomposto em operações menores, cada uma com uma responsabilidade bem definida.