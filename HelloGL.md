# Grupo 青蛙
Identificação do grupo:<br>
Leonardo Biaggiotti Beloti, 10390339<br>
 Lucas Iudi Corregliano Gallinari, 10389472<br>
 Yiou Wu, 10388769<br>

# Alteração para rotação

O que deve ser alterado é os parâmetros da função glm_rotate, esses parâmetros foram descritos na linha 145 “float rx = 0.0f, ry = 0.0f, rz = 0.0f” ,é apenas necessário alterar o número de rx,ry, e rz, para qualquer número diferente de 0. Fazendo isso a função glm_rotate localizado nas linhas 156, 157 e  158, vão fazer o cubo girar.Se por exemplo nós alterássemos essas variáveis para:<br> <br> 
float rx = 180.0f, ry = 90.0f, rz = 45.0f;<br> <br> 
O eixo x, giraria 180 radianos o eixo y, 90 radianos e o eixo z 30 radianos.

# Cores do Cubo

O que faz o cubo ter varias cores é o Glfloat colors[], que define as cores que posteriormente será mapeado no vetor  GLfloat vertices[], de forma que vértices[0] é mapeado a colors[0], então a vértice[0]= {0.0,0.5,0.0}, teria uma color[0]= {1,0,0}, ou seja, vermelho.<br> 
As faces do cubo que se encontrar entre os vértices terão valores transitórios entre as cores fornecidas, gerando um cubo colorido contendo varias variações das variáveis cores. É possível fazer o cubo ficar monocromático se todas as cores forem iguais, alterando a matriz para, por exemplo:<br> <br> 
    
    GLfloat colors[] = {
        1.0f, 0.0f, 0.0f,<br> 
        1.0f, 0.0f, 0.0f,<br> 
        1.0f, 0.0f, 0.0f,<br> 
    };
<br> 
deste jeito o cubo seria monocromático de cor vermelha.<br> 


# Código:

caso queira ver como ficou o resultado com essas alterações basta clicar no link: https://github.com/Lucas-IudiCG/Atividade-9-Computacao-Visual/blob/main/Atividade9.c <br>
para ver essas alterações que apesar de simples altera o comportamento do código.

# Fontes

# Rotação:
https://open.gl/transformations#:~:text=The%20glm%3A%3Arotate%20function,want%20to%20rotate%20points%20around.

# Cores
slides Aula 13:
https://profkishimoto.github.io/compvis07g-2024-1/conteudo/semana-13/Vetores,%20Matrizes,%20Transforma%C3%A7%C3%B5es%203D%20e%20Proje%C3%A7%C3%B5es.pdf

