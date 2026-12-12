# Pintando como Monet: pesquisa e transformação de imagens em Português Puro

## Objetivo

O programa **Pintando como Monet** é uma aplicação gráfica que permite pesquisar imagens na internet e transformá-las em composições artísticas por meio de um processo automatizado de pintura.

O usuário informa um tema ou assunto de interesse. O programa realiza uma pesquisa de imagens no Bing, obtém os endereços das imagens encontradas e apresenta os resultados em sua própria interface.

Cada imagem é processada antes de ser exibida. O programa aplica pequenas pinceladas de cores claras em posições aleatórias, produzindo uma textura visual que remete à pintura impressionista.

O nome faz referência ao pintor Claude Monet, conhecido por suas obras impressionistas e pelo uso de pinceladas para representar luz, cor e atmosfera.

Além do processamento de imagens, a aplicação permite navegar pelos resultados encontrados e imprimir a composição selecionada.

## Estrutura de dados

O programa utiliza algumas estruturas para organizar os elementos da interface e os resultados da pesquisa.

- **Botão:** contém uma caixa que define sua área de interação e um nome que identifica sua função.
- **Obra de arte:** contém a URL da imagem original e a pintura resultante do processamento.
- **Caixa de status:** armazena a área gráfica e a mensagem apresentada ao usuário.
- **Campo de texto:** contém a área gráfica e a string digitada pelo usuário.

As obras de arte são armazenadas em uma lista duplamente encadeada. Isso permite manter vários resultados de pesquisa e navegar entre eles sem precisar conhecer antecipadamente a quantidade de imagens disponíveis.

Uma variável separada identifica a obra de arte atualmente selecionada.

## Interface gráfica

A aplicação possui uma interface própria, composta por:

- Um plano de fundo com textura visual.
- Um campo de texto para digitação dos termos de pesquisa.
- Uma caixa de status para apresentar mensagens.
- Um botão para imprimir a obra de arte atual.
- Um botão para fechar o programa.
- Uma área central destinada à exibição da pintura.

### 1. Criação do plano de fundo

O plano de fundo é produzido por um procedimento aleatório.

Inicialmente, a tela é preenchida de branco. Em seguida, o programa escolhe 80 mil posições aleatórias e aplica pequenas elipses em tons que variam entre cinza muito claro e branco.

A atualização da tela ocorre periodicamente durante esse processo, permitindo acompanhar a construção da textura.

Ao terminar, o resultado é extraído da tela e armazenado como uma imagem, que poderá ser reutilizada durante as atualizações da interface.

### 2. Construção dos componentes

Os botões, o campo de texto e a caixa de status são posicionados em relação às dimensões da tela.

Os botões são construídos a partir de uma localização e de um nome. A largura é determinada pelo tamanho do texto, e a altura é definida por uma medida fixa.

Cada componente possui uma rotina própria de desenho. Isso permite reconstruir a interface sempre que necessário, sem duplicar a implementação de cada elemento.

## Pesquisa de imagens na internet

A pesquisa é iniciada quando o usuário digita um texto e pressiona Enter.

O programa realiza as seguintes operações:

1. Verifica se o campo de texto contém algum conteúdo.
2. Exibe a mensagem "Pensando...".
3. Define o endereço de pesquisa do Bing Imagens.
4. Converte o texto digitado em um texto de consulta.
5. Acrescenta a consulta ao endereço da pesquisa.
6. Acessa a URL pela rede e obtém o conteúdo HTML da página.
7. Percorre o documento para localizar os endereços das imagens.
8. Cria uma lista de obras de arte com os resultados encontrados.

O programa utiliza um percorredor de texto para examinar o HTML retornado pelo serviço de pesquisa. Esse percorredor identifica trechos que correspondem a atributos `src` de imagens e extrai seus respectivos endereços.

A implementação também contém uma alternativa para as diretrizes de pesquisa do Google Imagens, embora a rotina principal utilize as diretrizes do Bing.

## Processamento das imagens

Esta é a etapa central da aplicação.

Cada resultado da pesquisa é representado inicialmente por sua URL. A imagem propriamente dita só é carregada quando o usuário navega até aquele resultado.

Isso evita processar antecipadamente todas as imagens encontradas.

### 1. Carregamento e preparação

Quando uma obra de arte é selecionada, o programa verifica se sua pintura já foi produzida.

Caso ainda não tenha sido processada, cria uma imagem utilizando sua URL e redimensiona o conteúdo para 700 por 628 pixels.

A imagem é centralizada na área de exibição, sobre o plano de fundo previamente construído.

### 2. Aplicação das pinceladas

Depois de posicionar a imagem, o programa executa 20 mil operações de pintura em posições aleatórias próximas à área da imagem.

Para cada posição escolhida, realiza duas operações:

1. Obtém a cor original do pixel naquela localização.
2. Verifica se a cor é suficientemente clara.

Se a cor não for muito clara, nenhuma alteração é realizada.

Caso seja, o programa escolhe aleatoriamente uma nova cor entre cinza muito claro e branco e aplica uma pequena pincelada naquela posição.

As pinceladas são representadas por pequenas elipses, produzindo variações na textura das regiões claras da imagem.

Ao concluir o processamento, o resultado é extraído da tela e armazenado como a pintura correspondente àquela obra de arte. A imagem temporária utilizada durante o processamento é então destruída.

### 3. Armazenamento dos resultados

Cada obra de arte mantém sua própria pintura depois de concluída.

Assim, quando o usuário retorna a um resultado anteriormente visualizado, o programa não precisa repetir o processamento.

A função que determina se uma obra de arte está concluída verifica se sua pintura já existe.

## Navegação entre as obras de arte

Os resultados da pesquisa são armazenados em uma lista duplamente encadeada, permitindo navegar entre as imagens.

O programa implementa os seguintes comandos de navegação:

| Tecla | Operação |
|---|---|
| `Home` | Vai para a primeira obra de arte. |
| `End` | Vai para a última obra de arte. |
| `Page Down` | Avança para a próxima obra de arte. |
| `Page Up` | Retorna à obra de arte anterior. |

Ao selecionar uma obra de arte, o programa verifica se ela já foi processada. Caso contrário, realiza o processamento antes de exibi-la.

Se não houver uma obra de arte anterior ou posterior, o programa avisa o usuário.

## Sistema de eventos

A aplicação utiliza um sistema de eventos para responder às interações do usuário.

Em vez de executar uma sequência fixa de operações, o programa aguarda continuamente novos eventos e os encaminha para rotinas específicas.

São tratados quatro grupos principais:

- **Movimentação do cursor:** permite restaurar a seta do mouse.
- **Atualização da tela:** redesenha os componentes gráficos.
- **Clique do botão esquerdo:** verifica se o usuário selecionou algum botão.
- **Pressionamento de tecla:** interpreta caracteres e comandos especiais.

O tratamento do teclado contempla caracteres imprimíveis, teclas modificadoras, Esc, Backspace, Enter, Home, End, Page Up e Page Down.

As teclas `Q` e `P` também possuem funções especiais: a primeira encerra o programa e a segunda solicita a impressão da obra de arte atual.

## Impressão

A aplicação permite imprimir a composição selecionada.

Ao receber o comando de impressão, verifica se existe uma obra de arte atual. Caso exista, inicia o processo de impressão, seleciona uma folha, centraliza a pintura na página e encaminha a imagem para impressão.

Ao terminar, apresenta a mensagem "Impresso" na caixa de status.

A impressão também pode ser solicitada pelo botão correspondente ou pela tecla `P`.

## Encerramento e gerenciamento de memória

Ao encerrar a aplicação, o programa libera os recursos que foram alocados durante a execução.

O plano de fundo é destruído e todas as obras de arte armazenadas na lista são liberadas.

Esse procedimento demonstra a importância de controlar o ciclo de vida dos recursos gráficos e das estruturas dinâmicas, especialmente em aplicações que trabalham com imagens e comunicação pela rede.

## Conceitos de programação demonstrados

O exemplo reúne uma variedade de recursos:

- **Programação gráfica:** construção de interfaces, botões, caixas, campos de texto e imagens.
- **Programação orientada a eventos:** tratamento de teclado, mouse e atualização da tela.
- **Comunicação pela rede:** acesso a páginas e obtenção de conteúdo remoto.
- **Processamento de texto:** percorrimento e interpretação de trechos de documentos HTML.
- **Processamento de imagens:** carregamento, redimensionamento, extração e manipulação de pixels.
- **Geração aleatória:** escolha de posições e cores para a produção das pinceladas.
- **Estruturas dinâmicas:** armazenamento dos resultados em uma lista duplamente encadeada.
- **Gerenciamento de memória:** alocação e destruição de imagens e estruturas.
- **Impressão:** integração com os recursos de saída física do sistema.
- **Modularização:** separação das responsabilidades em rotinas independentes.

## Considerações sobre a solução

O Pintando como Monet representa um avanço significativo em relação aos exemplos anteriores.

Enquanto o problema das 100 portas demonstra simulação e estruturas de dados, e a agenda telefônica acrescenta gerenciamento de memória e interação pelo terminal, o Basteroids introduz animação e processamento gráfico interativo.

Este programa amplia ainda mais esse conjunto, demonstrando que o Português Puro também pode integrar diferentes recursos do sistema operacional e serviços externos.

A aplicação combina interface gráfica, eventos, acesso à rede, interpretação de documentos HTML, processamento de imagens e impressão em um único programa.

O exemplo também demonstra uma característica importante da linguagem: operações complexas podem ser organizadas em rotinas com responsabilidades específicas, mantendo a leitura do algoritmo próxima da descrição do que o programa efetivamente realiza.