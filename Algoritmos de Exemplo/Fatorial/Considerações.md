# Cálculo do fatorial em Português Puro

## Objetivo

Este programa calcula o fatorial de um número inteiro informado pelo usuário.

O fatorial de um número natural \(n\), representado por \(n!\), corresponde ao produto de todos os números inteiros positivos menores ou iguais a ele.

Sua definição matemática é:

[ n! = n (n-1) (n-2)  ]

Por definição, o fatorial de zero é igual a 1:

[ 0! = 1 ]

Por exemplo:

[ 5! = 5     = 120 ]

## Estratégia adotada

A solução utiliza um algoritmo iterativo, baseado em um contador e em uma variável acumuladora.

Em vez de utilizar chamadas recursivas, o programa multiplica sucessivamente o resultado pelos números inteiros de 2 até o número informado.

Essa abordagem mantém o controle da execução em um único laço de repetição.

## Funcionamento do algoritmo

### 1. Validação da entrada

Antes de iniciar o cálculo, o programa verifica se o número informado é negativo.

Caso seja, apresenta uma mensagem de aviso e retorna sem realizar o cálculo.

Isso é necessário porque o fatorial, na definição apresentada, não está definido para números inteiros negativos.

### 2. Inicialização do resultado

O resultado é inicialmente definido como 1.

Essa inicialização também permite tratar corretamente os casos especiais:

- Para zero, o resultado permanece 1.
- Para um, o resultado também permanece 1.

Como esses valores não exigem multiplicações, a rotina retorna imediatamente.

### 3. Cálculo iterativo

Para números maiores que 1, o contador é inicializado com o valor 2.

O programa executa um laço no qual:

1. Multiplica o resultado atual pelo contador.
2. Incrementa o contador.
3. Verifica se o contador ultrapassou o número informado.

O procedimento termina quando todos os fatores necessários foram multiplicados.

Por exemplo, para calcular o fatorial de 5:

| Iteração | Operação | Resultado |
|---|---|---:|
| Inicialização | Resultado = 1 | 1 |
| 1 | 1 × 2 | 2 |
| 2 | 2 × 3 | 6 |
| 3 | 6 × 4 | 24 |
| 4 | 24 × 5 | 120 |

Ao final, o resultado armazenado corresponde a (5! = 120).

## Interação com o usuário

A rotina principal define a aplicação como sendo do tipo console e apresenta uma mensagem solicitando um número.

A entrada é inicialmente recebida como um trecho de texto e posteriormente convertida para um número.

Em seguida, o programa chama a rotina responsável pelo cálculo e apresenta o resultado no terminal.

Essa separação permite reutilizar o algoritmo do fatorial em outros programas, sem depender de uma interface específica.

## Conceitos de programação demonstrados

- **Variáveis:** armazenamento do número, do contador e do resultado.
- **Operações aritméticas:** multiplicação e incremento.
- **Estruturas condicionais:** validação de números negativos e tratamento de casos especiais.
- **Laços de repetição:** execução sucessiva das multiplicações.
- **Conversão de tipos:** transformação da entrada textual em um número.
- **Modularização:** separação do cálculo e da interação com o usuário.

## Considerações sobre a solução

O exemplo demonstra como um problema matemático pode ser traduzido diretamente em um algoritmo estruturado.

A rotina de cálculo não depende da entrada e saída do terminal, podendo ser reutilizada por qualquer outra parte do programa.

A implementação também evidencia a importância de tratar casos especiais antes de executar o algoritmo principal, evitando operações desnecessárias e garantindo o comportamento correto para zero, um e números negativos.

Trata-se de um exemplo introdutório adequado para apresentar variáveis, condições, operações aritméticas e repetição em Português Puro.