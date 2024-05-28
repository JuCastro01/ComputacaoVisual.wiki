## O que deve ser alterado no código original para que o programa exiba um cubo de cores que fica girando em um ou mais eixos sem parar?


Primeiramente é necessário que sejam modificadas as definições dos vértices, para que em vez de um triângulo renderize um cubo e a cada um atribuir uma das seguintes cores vermelho, verde, azul, ciano, amarelo, magenta,branco e preto, de forma que branco fique oposto ao preto, verde fique oposto ao magenta, azul fique oposto ao amarelo e ciano fique oposto ao vermelho.
Para desenhar usaremos os vértices definidos em um espaço 3d e então é preciso criar um loop onde na janela principal, utilizando glrotate e glperspective sãoo definidos o eixo de rotação e a matriz que mostra a projeção do cubo do ambiente 3d e seu ponto de vista. Esse loop deve ser quebrado ao fechar a janela.



Referencias:
https://www.inf.pucrs.br/~pinho/CG/Aulas/OpenGL/Basico3D/OpenGL3D.html
https://www.khronos.org/opengl/wiki/Viewing_and_Transformations