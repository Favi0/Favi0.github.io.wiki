### Binary Classification

Al implementar una red neuronal hay algunas tecnicas que son utiles

    si se tiene un training set de m ejemplos
        en ves de usar un for loop es mejor procesar todo el set con vectorizacion
    la organizacion se divide en una pasada forward y una pasada backwards
    
Regresion logistica
1
    algoritmo para clasificaicon binaria
        tenemos una entrada que puede ser una imagen
        usamos Y para denotar la etiqueta de salida 1 (gato) 0 ( no gato )
        
    una imagen se representa con una matriz de pixeles 
        para transformarlos se los desencadena a un vector de caracteristicas X
        si la img es de 64x64 , la dimension de x sera 
            64*64*3 debido a los 3 canales R G y B
            la dimension sera 12288
            
    Nuestra meta es aprender un clasificador que pueda tomar una imagen representada por X
        y predecir la etiqueta correspondiente 
            es decir si es un gato  o NO
            
Notacion

2

    un par ordenado se representa como (x,y)
        X es Nx(longitud del vector de caract) dimensional
        y es 0 o 1 
    de los m training examples , cada uno de ellos se escribira (x^(i),y^(i))
    
    para poner los m training examples de forma compacta vamos a definir una matriz x mayuscula
        cada columna de X seria un ejemplo de entrenamiento
            cada fila son las componentes de ese ejemplo de entrenamiento
            
        entonces X tiene una dimension de Nx x m 
            osea la dimension del vector de caracteristicas por el numero de muestras 
    
    de igual manera definimos un vector Y para las salidas de cada muestra
        cada columna es la salida de cada ejemplo
        tiene dimension 1xm