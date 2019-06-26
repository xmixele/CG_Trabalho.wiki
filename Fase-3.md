# Phong, Iluminação e Curva

### Requisitos:
* Shader próprio incluindo o modelo de iluminação e tonalização phong;
* Implementação de uma curva na cena: movimento ou objeto.

### Solução desenvolvida:
Para o shader próprio, incluímos o modelo de iluminação e tonalização Phong ao definirmos os coeficientes de ambiente, difusão e especular, assim como a variável declarada como "_shininess_". Adaptamos o fragment shader já utilizado na Fase 2 para calcularmos o modelo de iluminação e tonalização Phong. O material gerado desta tonalização foi aplicado ao objeto 'Alien'. Para o objeto 'Dino', aplicamos a tonalização Phong também, mas este com a biblioteca MeshPhongMaterial do ThreeJS.

O grupo optou por aplicar a Curva de Bézier na terceira câmera que foi implementada na fase anterior. Para isso, utilizamos a biblioteca CubicBezierCurve3 para definir os pontos de controle a serem utilizados. E as funções `updateCurve()` e `bezierCamera()` nos auxiliaram a tornar a repetição da câmera sob a curva. Até o momento, temos então 3 câmeras:
1. Câmera estática;
2. Câmera percorrendo de um ponto a outro com rotação;
3. Câmera com curva de Bézier.

**Observação:** As bibliotecas ThreeJS foram utilizadas em vários pontos, conforme descrito acima. Mas  para o shader, o grupo implementou o seu próprio, conforme exigido em aula, manipulando-o dentro do vertexShader e fragmentShader.