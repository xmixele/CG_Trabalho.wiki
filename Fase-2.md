# Objetos, interação, câmeras e matrizes

### Requisitos:
* Visualização de pelo menos dois objetos diferentes;
* Alguma interação do usuário (teclado ou mouse), movendo pelo menos um dos objetos;
* Construção das matrizes na CPU para envio a GPU:
* Matriz de Transformação do modelo (uma diferente para cada modelo);
* Matriz de Visualização (uma para toda a a cena);
* Duas posições distintas de câmeras.

### Solução desenvolvida:
A equipe decidiu inserir mais um _.obj_ na cena, denominado Alien. O arquivo foi retirado do repositório: https://free3d.com/3d-models/obj. Redimensionamos o objeto para o volume de visão, ao lado do dinossauro inserido na fase anterior. A ideia do grupo é seguir a linha de utilização de objetos pré-históricos. O usuário é capaz de interagir com o dinossauro, movendo-o nos eixos X, Y e Z através do teclado. Cada objeto possui sua própria matriz de transformação e a cena possui sua própria matriz também. Para a cena, estão disponíveis 3 formas de redimensionar a câmera, e é o usuário que faz o controle.

### Código:

O código possui caráter incremental. Então todos os elementos gráficos e de funções usadas na Fase 1, também usamos nesta.

Para permitir que o usuário visualize a câmera em três posições diferentes, pode-se clicas nas teclas 1, 2 ou 3, e também para a movimentação do objeto através das teclas W, A, S, D, SPACE, BACKSPACE, foi setado o código das teclas para esta funcionalidade na função:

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

E por fim, foram corrigidas a escala e rotação. 