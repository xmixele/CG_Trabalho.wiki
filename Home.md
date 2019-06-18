# Atividade Prática

Este trabalho prático foi desenvolvido para a disciplina de Computação Gráfica, ministrada pelo professor Dr. Mário Liziér. E possui como objetivo aplicar funcionalidades vistas em sala de aula, como matriz de transformação, shaders, iluminação, câmeras, etc. Com este intuito, o grupo decidiu utilizar a biblioteca ThreeJS, com a utilização da linguagem JavaScript. 

## Apresentação

Até o presente momento, é possível visualizar na cena dois animais pré-histórico: um dinossauro e outro nomeado 'alien'. O usuário também é capaz de interagir com o dinossauro, movendo-o nos eixos X, Y e Z através do teclado. Cada objeto possui sua própria matriz de transformação e a cena possui sua própria matriz também. Para a cena, estão disponíveis 3 formas de redimensionar a câmera, e é o usuário que faz o controle.

## Como utilizar

* **Posicionamento da câmera:** é possível mudar clicando com o botão esquerdo do mouse e rotacionando a cena para a posição desejada.
* **Câmeras distintas:** as teclas '1', '2', '3' mudam a câmera.
As câmeras 1 e 3 possuem posicionamento estático e a câmera 2 possui movimento curvo e ao fim, rotacionamento.
* **Movimentação do dinossauro:** teclas 'W' (cima), 'S' (baixo), 'A' (esquerda), 'D' (direita), 'SPACE' (frente), 'BACKSPACE' (atrás).

## Código

As função utilizada pela biblioteca ThreeJS que encarrega-se de carregar o objeto:

`loader.load` 

Definimos no código um elemento renderizador para os objetos:

`renderer = new THREE.WebGLRenderer(); renderer.render(scene, camera);`

Para permitir que o usuário visualize a câmera em três posições diferentes, clicando com o mouse as teclas 1, 2 ou 3, e também para a movimentação do objeto através das teclas W, A, S, D, SPACE, BACKSPACE, foi setado o código das teclas para esta funcionalidade na função:

`function key(e)` 

Para mudar as coordenadas da câmera no cenário, em que os parâmetros do método correspondem as posições X, Y e Z, também na função descrita acima:

`camera.position.set()`

Para a Matriz de Visualização, referenciamos o objeto camera e aplicamos uma nova matriz que realiza a translação do objeto para a posição x=-50, y=0 e z=1200, de acordo com a linha de comando abaixo:

`camera.applyMatrix(new THREE.Matrix4().makeTranslation(-50, 0, 1200));`

A mesma diretiva acima foi utilizada para a matriz de visualização da cena.

`matrixScene = new THREE.Matrix4().makeTranslation(-50, 0, 1200);`

Para a matriz de transformação dos objetos foram utilizados:

`matrixDino = new THREE.Matrix4().makeTranslation(-200, -305, 0);`

`matrixAlien = new THREE.Matrix4().makeTranslation(300, -305, 0);`

E após, foram corrigidas a escala e rotação. Também foi aplicado textura em um dos objetos.


