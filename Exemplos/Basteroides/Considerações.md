# Basteroids: um jogo gráfico em Português Puro

## Objetivo

O Basteroids é um pequeno jogo inspirado em *Asteroids*, desenvolvido em Português Puro para demonstrar a criação de aplicações gráficas interativas.

O jogador controla uma torreta posicionada no centro da tela. Ao pressionar as setas direcionais, pode girar a torreta. Ao pressionar a barra de espaço, dispara um raio que elimina as bolas atingidas.

Enquanto isso, bolas de diferentes tamanhos atravessam a tela, ricocheteando nas bordas e umas nas outras. Caso alguma delas colida com a torreta, o jogo termina.

Diferentemente dos exemplos anteriores, que funcionam exclusivamente por meio do terminal, este programa utiliza recursos gráficos para desenhar objetos, detectar interações e produzir animações.

## Estrutura de dados

O programa utiliza duas estruturas principais:

- **Bola:** representa um objeto que se movimenta pela tela. Armazena seu raio, sua cor, sua localização, seus deslocamentos horizontal e vertical e um sinalizador que indica se está visível.
- **Torreta:** representa o objeto controlado pelo jogador. Armazena seu raio, sua localização e sua direção.

As bolas são armazenadas em uma lista duplamente encadeada. Isso permite que o jogo trabalhe com vários objetos independentes, percorrendo-os para atualizar seus estados e desenhá-los na tela.

A torreta, por sua vez, é armazenada em uma variável própria, pois existe apenas uma durante a execução.

## Ciclo principal do jogo

A rotina principal organiza a execução do jogo em etapas:

1. Inicializa os componentes gráficos.
2. Cria a torreta.
3. Cria as bolas.
4. Inicia o ciclo de execução.

Durante cada repetição do ciclo, o programa verifica se o jogador pressionou a tecla Esc ou se ocorreu uma colisão fatal.

Caso o jogo continue, as bolas são movimentadas, a direção da torreta é atualizada conforme as teclas direcionais e os disparos são processados quando a barra de espaço é pressionada.

Por fim, a tela é redesenhada para refletir o estado atual do jogo.

Esse ciclo é repetido continuamente até que o jogador encerre a execução ou perca a partida.

## Criação dos objetos

### 1. Criação das bolas

O jogo cria inicialmente dez bolas.

Cada uma é alocada individualmente e acrescentada à lista. Seu raio é escolhido aleatoriamente dentro de um intervalo, assim como sua cor e seus sentidos iniciais de deslocamento.

As bolas recebem uma velocidade horizontal e outra vertical. A direção de cada componente é determinada aleatoriamente, produzindo movimentos variados.

A localização inicial também é escolhida aleatoriamente, respeitando os limites da tela e evitando posições próximas demais da torreta ou de outras bolas.

Finalmente, o sinalizador de visibilidade é ativado.

### 2. Criação da torreta

A torreta é alocada e posicionada no centro da tela.

Seu raio é definido como meia polegada. A direção inicial é fornecida pela orientação padrão do contexto gráfico.

## Movimento e colisões

### 1. Movimento das bolas

A cada ciclo do jogo, o programa percorre a lista de bolas.

As bolas que não estão visíveis são ignoradas. Para cada bola visível, sua localização é atualizada somando os deslocamentos horizontal e vertical às respectivas coordenadas.

Em seguida, o programa verifica se ela ultrapassou os limites da área de jogo.

Quando uma bola alcança uma das bordas, o deslocamento correspondente é invertido, produzindo um efeito de ricochete.

### 2. Colisões entre bolas

Para detectar colisões entre duas bolas, o programa calcula a distância entre seus centros.

Como a distância real não precisa ser obtida por meio de uma raiz quadrada, a implementação utiliza uma comparação entre quadrâncias.

A quadrância corresponde ao quadrado da distância euclidiana:

\[
d^2 = (x_1-x_2)^2 + (y_1-y_2)^2
\]

O programa compara esse resultado com o quadrado da soma dos raios das duas bolas.

Se a distância entre os centros for menor ou igual à soma dos raios, considera-se que ocorreu uma colisão.

Quando isso acontece, os deslocamentos horizontal e vertical da primeira bola são invertidos conforme sua posição relativa à outra bola.

### 3. Colisão com a torreta

A colisão entre uma bola e a torreta utiliza o mesmo princípio geométrico.

O programa calcula a quadrância entre os centros dos objetos e compara o resultado com o quadrado da soma de seus raios.

Se houver interseção entre os dois círculos, o sinalizador de fim de jogo é ativado.

## Sistema de disparo

O disparo é representado por uma linha reta que parte da localização da torreta e segue na direção para a qual ela está apontada.

Quando o jogador pressiona a barra de espaço, o programa:

1. Posiciona o contexto gráfico na torreta.
2. Define a localização inicial da linha.
3. Configura a espessura e a cor do traço.
4. Desenha uma linha de doze polegadas.
5. Atualiza a tela para apresentar o disparo.
6. Verifica quais bolas são atingidas pela linha.
7. Torna invisíveis as bolas atingidas.

A verificação de colisão entre uma bola e o disparo considera a distância entre o centro da bola e a linha reta, levando em conta também os limites do segmento.

A rotina utiliza subdivisões sucessivas da linha para aproximar essa distância, evitando depender de cálculos trigonométricos convencionais.

## Desenho e atualização da tela

A rotina de exibição é responsável por reconstruir a imagem do jogo.

Primeiramente, a tela é preenchida com a cor preta. Em seguida, são desenhadas as bolas visíveis e a torreta.

Cada bola é representada por uma elipse preenchida com sua respectiva cor. Seu tamanho corresponde ao dobro do raio.

A torreta também é representada por uma elipse, mas com preenchimento transparente e contorno branco. Uma linha vermelha indica sua direção atual.

Quando o sinalizador de fim de jogo está ativo, a rotina apresenta a mensagem **FIM DE JOGO** em vermelho, no centro da tela.

A atualização da tela ocorre após o desenho dos elementos, permitindo que o usuário acompanhe continuamente os movimentos e as interações.

## Conceitos de programação demonstrados

O Basteroids reúne conceitos que vão além dos exemplos anteriores:

- **Programação gráfica:** desenho de formas geométricas, linhas, cores e textos.
- **Interação com o teclado:** leitura contínua do estado das teclas.
- **Animação:** atualização sucessiva das posições dos objetos.
- **Geometria computacional:** cálculo de distâncias e detecção de interseções.
- **Trigonometria racional:** operações geométricas sem depender necessariamente de números de ponto flutuante.
- **Estruturas dinâmicas:** utilização de listas duplamente encadeadas.
- **Gerenciamento de memória:** alocação e destruição dos objetos.
- **Modularização:** separação das operações de criação, movimento, colisão, desenho e disparo.
- **Controle de estado:** utilização de sinalizadores para representar situações como visibilidade e fim de jogo.

## Considerações sobre a solução

O Basteroids demonstra que o Português Puro não está limitado à criação de algoritmos acadêmicos ou aplicações de console.

O mesmo modelo de programação estruturada utilizado nos exemplos anteriores também pode ser empregado na construção de aplicações gráficas interativas.

O programa combina estruturas de dados, operações matemáticas, gerenciamento de memória, entrada de dispositivos e recursos gráficos em uma aplicação única.

Assim, este exemplo permite demonstrar uma progressão didática: depois de trabalhar com algoritmos e estruturas de dados em programas de console, o estudante pode avançar para aplicações que respondem a eventos externos e apresentam resultados visualmente.