# Direct3D

## Descrição:
Direct3D é uma API gráfica feita pela Microsoft para o Windows. O Direct3D é utilizado em aplicações de renderização tridimensional onde a performance é importante, por exemplo: video-games. Nesta API é utilizada a aceleração de hardware da placa de vídeo do computador, permitindo a aceleração de hardware da renderização 3D do pipeline.

## Pipeline:

> ![](https://learn.microsoft.com/pt-br/windows/win32/direct3d11/images/d3d11-pipeline-stages.jpg)

_A API Microsoft Direct3D 11 define um processo para converter um grupo de vértices, texturas, buffers e estados em uma imagem na tela. Esse processo é descrito como um pipeline de renderização com vários estágios distintos. Os diferentes estágios do pipeline do Direct3D 11 são:_

* Montador de Entrada (Input-Assembler): Lê os dados de vértice de um buffer de vértices fornecido pela aplicação e os encaminha pelo pipeline.

* Shader de Vértices (Vertex Shader): Realiza operações em um único vértice por vez, como transformações, skinning ou iluminação.

* Shader de Casco (Hull Shader): Realiza operações em conjuntos de pontos de controle de patch e gera dados adicionais conhecidos como constantes de patch.

* Tessellator: Subdivide a geometria para criar representações de ordem superior do casco.

* Shader de Domínio (Domain Shader): Realiza operações nos vértices produzidos pela etapa de tesselação, de maneira semelhante a um shader de vértices.

* Shader de Geometria (Geometry Shader): Processa primitivas inteiras, como triângulos, pontos ou linhas. Dada uma primitiva, essa etapa a descarta ou gera uma ou mais novas primitivas.

* Saída de Fluxo (Stream-Output): Pode gravar os resultados da etapa anterior na memória. Isso é útil para recircular dados de volta para o pipeline.

* Rasterizador: Converte primitivas em pixels, enviando esses pixels para o shader de pixel. O rasterizador também pode realizar outras tarefas, como recortar o que não é visível ou interpolar dados de vértices em dados por pixel.

* Shader de Pixel (Pixel Shader): Determina a cor final do pixel a ser escrita no destino de renderização e também pode calcular um valor de profundidade a ser escrito no buffer de profundidade.

* Fusão de Saída (Output-Merger): Funde vários tipos de dados de saída (valores do shader de pixel, mistura alfa, profundidade/máscara de profundidade…) para construir o resultado final.

_Fontes: https://learn.microsoft.com/pt-br/windows/win32/direct3d11/overviews-direct3d-11-graphics-pipeline_

## Linguagens de shading suportadas:

O Direct3D, suporta várias linguagens de shading para criar e manipular shaders usados nos estágios de processamento gráfico, sendo as principais: HLSL (High-Level Shading Language), GLSL (OpenGL Shading Language) e Assembly Shader, porém a mais utilizada e recomendada pela Microsoft é a HLSL, pois possui compatibilidade com a API DirectCompute que é a responsável pelo processamento dos shaders, ou seja as outras linguagens podem ser utilizadas, mas para um funcionamento mais eficaz a conversão para o HLSL é recomendada.

## Exemplo de código:

O repositório a seguir contem o código exemplificando a renderização de um triangulo utilizando a API Direct3D.

https://github.com/microsoft/DirectX-Graphics-Samples/tree/master/Samples/Desktop/D3D12HelloWorld/src/HelloTriangle 

A imagem a seguir é a saida resultante dessa renderização:

![](https://learn.microsoft.com/en-us/samples/microsoft/directx-graphics-samples/d3d12-hello-world-samples-win32/media/d3d12helloworlds.png)

## Exemplo de código de shading:

O repositório a seguir contem o código exemplificando a renderização de shaders utilizando VRS (Variable Rate Shading) que é o metodo de shading que priorisa a performance, aplicando o shading em areas em vez de aplicar pixel a pixel.

[https://github.com/microsoft/DirectX-Graphics-Samples/blob/master/Samples/Desktop/D3D12VariableRateShading/src/Common.hlsli](https://github.com/microsoft/DirectX-Graphics-Samples/blob/master/Samples/Desktop/D3D12VariableRateShading/src/Common.hlsli)



Fontes: 
https://learn.microsoft.com/pt-br/windows/win32/direct3d
https://learn.microsoft.com/pt-br/windows/win32/direct3d11/overviews-direct3d-11-graphics-pipeline
https://learn.microsoft.com/en-us/samples/microsoft/directx-graphics-samples/d3d12-hello-world-samples-win32/
