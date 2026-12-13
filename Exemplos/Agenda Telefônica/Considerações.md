# Agenda telefônica em Português Puro

## Objetivo

Este programa demonstra a implementação de uma agenda telefônica interativa, permitindo cadastrar, consultar, modificar, excluir e listar contatos por meio de comandos digitados diretamente no terminal.

Além de apresentar uma aplicação prática, o exemplo demonstra como o Português Puro permite organizar dados e operações em rotinas independentes, utilizando estruturas de dados dinâmicas.

## Estrutura de dados

A solução utiliza duas estruturas principais:

- **Contato:** uma estrutura composta por duas strings, destinadas ao armazenamento do nome e do número de telefone.
- **Agenda telefônica:** uma lista duplamente encadeada de contatos.

Cada elemento da lista representa um contato. A estrutura duplamente encadeada permite inserir e remover elementos dinamicamente, sem exigir que os demais contatos sejam deslocados na memória.

A quantidade de contatos não precisa ser definida antecipadamente. Novos elementos são alocados conforme necessário e liberados quando removidos.

## Funcionamento do programa

A aplicação funciona por meio de um pequeno interpretador de comandos. Ao iniciar, apresenta as operações disponíveis e aguarda a entrada do usuário.

Cada comando é identificado e encaminhado para uma rotina específica. Depois de executar a operação solicitada, o programa retorna ao laço principal e aguarda um novo comando.

Os comandos disponíveis são:

| Comando | Operação |
|---|---|
| `Adicionar` | Cadastra um novo contato. |
| `Alterar` | Modifica o telefone de um contato existente. |
| `Mudar` | Sinônimo de Alterar. |
| `Excluir` | Remove um contato da agenda. |
| `Apagar` | Sinônimo de Excluir. |
| `Encontrar` | Localiza um contato pelo nome. |
| `Listar` | Exibe todos os contatos cadastrados. |
| `Ajuda` | Apresenta a lista de comandos. |
| `Sair` | Encerra a aplicação. |
| `Fechar` | Sinônimo de Sair. |

## Operações sobre os contatos

### 1. Adicionar

A rotina de cadastro aloca memória para um novo contato e acrescenta esse elemento à agenda.

Em seguida, solicita ao usuário o nome e o número de telefone, armazenando cada informação no respectivo campo da estrutura.

Ao concluir, apresenta uma mensagem confirmando o cadastro.

### 2. Alterar

A rotina solicita o nome do contato que deverá ser modificado e realiza uma busca na agenda.

Caso o contato não seja encontrado, apresenta uma mensagem informativa e encerra a operação.

Caso contrário, solicita o novo número de telefone e atualiza o campo correspondente. O nome e a posição do contato na lista permanecem inalterados.

### 3. Excluir

A exclusão também começa pela localização do contato pelo nome.

Quando encontrado, o elemento é removido da lista e sua memória é liberada. Dessa maneira, o programa evita manter alocações desnecessárias após a remoção de um registro.

### 4. Encontrar

A busca solicita o nome do contato e percorre a agenda até encontrar um registro correspondente.

Se não houver correspondência, informa que o contato não foi encontrado. Caso contrário, apresenta seu nome e número de telefone.

A implementação utiliza uma comparação por prefixo: o nome armazenado deve começar com a string informada pelo usuário. Portanto, também é possível localizar um contato digitando apenas o início de seu nome.

### 5. Listar

A listagem percorre sequencialmente todos os elementos da lista, apresentando o nome e o telefone de cada contato.

Ao final, informa a quantidade de registros existentes na agenda, utilizando a forma singular ou plural conforme o resultado.

## Gerenciamento de memória

Um aspecto importante deste exemplo é o gerenciamento explícito da memória utilizada pelos contatos.

A memória é alocada individualmente durante a inclusão de novos registros. Na exclusão, o elemento é primeiro removido da estrutura e depois destruído.

Ao encerrar o programa, toda a agenda telefônica é destruída, liberando os recursos que ainda estavam alocados.

Essa abordagem demonstra como estruturas dinâmicas podem ser utilizadas para representar coleções cujo tamanho varia durante a execução.

## Conceitos de programação demonstrados

O exemplo reúne diversos conceitos fundamentais:

- **Tipos compostos:** criação de uma estrutura que agrupa informações relacionadas.
- **Listas duplamente encadeadas:** organização dinâmica de elementos.
- **Strings:** armazenamento e manipulação de dados textuais.
- **Alocação e liberação de memória:** gerenciamento do ciclo de vida dos contatos.
- **Rotinas:** divisão da aplicação em operações independentes.
- **Laços de repetição:** percorrimento da agenda e interpretação contínua dos comandos.
- **Estruturas condicionais:** identificação dos comandos e tratamento de situações excepcionais.
- **Entrada e saída:** interação com o usuário por meio do terminal.

## Considerações sobre a solução

Diferentemente do problema das 100 portas, que apresenta uma simulação com um número predeterminado de elementos, a agenda telefônica trabalha com uma quantidade variável de registros e exige operações de inserção, consulta, alteração e remoção.

Apesar dessa diferença, ambos os exemplos utilizam listas duplamente encadeadas como estrutura fundamental.

O programa demonstra que o Português Puro permite desenvolver aplicações interativas e trabalhar com estruturas dinâmicas, gerenciamento de memória e organização modular, sem depender de uma sintaxe convencional baseada em palavras-chave em inglês.