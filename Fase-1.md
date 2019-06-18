# Modelo e _Shaders_

### Requisitos:
* Visualização de um modelo mais complexo;
* Utilização simples de shaders, apenas redimensionamento para o volume de visão.

### Solução desenvolvida:
A equipe decidiu utilizar um _.obj_ de dinossauro como modelo, e aplicamos uma textura neste objeto. O arquivo foi retirado do repositório: https://free3d.com/3d-models/obj. Redimensionamos o objeto para o volume de visão, de modo que conseguimos obter interação com o mouse, para aplicarmos o zoom e também rotacionarmos o objeto na cena.

### Código:
As função utilizada pela biblioteca ThreeJS que encarrega-se de carregar o objeto:

`loader.load` 

Definimos uma câmera perspectiva e alteramos sua posição através do comando:

`camera.position.set()`

Utilizamos a mesma premissa para alterar a posição do objeto.

Definimos no código um elemento renderizador para os objetos:

`renderer = new THREE.WebGLRenderer(); renderer.render(scene, camera);`

Além disso, criamos uma cena para inserir no volume de visão todos os elementos gráficos desta fase e das próximas.