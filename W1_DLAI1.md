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

### Regresion logistica

Regresion logistica 
3

    es un algoritmo q se usa cuando la etiqueta de salida Y es de aprendizaje supervisado 1 o 0
    
    dado un input vector x
        queremos un algoritmo que devuelva una prediccion y^
            y^=P(y=1|x)
                queremos que Y nos diga cual es la chance de que x sea un gato por ejemplo
    
    como x pertenece a R^Nx
        entonces necesitamos los parametros de regresion logistica
            w perteneciente a R^NX
            B perteneciente a R
            
    y^ = w'x+b puede ser mayor que 1 o menor 0 , lo cual no tiene sentido 
        se aplica entonces la sigmoidea a ese producto
        
    Se puede definir a Xo=1 para poder expresar la salida como la sigmoidea del producto de la transpuesta por X

### Loss Function/ Cost Function

4

Para entrenar los parametros w y b de la regresion logistica
    hay que definir una funcion de coste para emtrenar con el algoritmo
    
    sabemos que la salida de la regresion logistica es
        y^=sigmoid(w'x+b)    siendo sigmoid(z)=1/(1+e^-z)
    para aprender los parametros hay que contar con un conjunto de entrenamiento
        nuestras predicciones en el training set deberan ser parecidas a lo que devuelve logistic reg
   
la funcion de perdida L es una funcion q se define para ver que tan buena es nuestra salida y^   
    cuando la salida es Y 
    debemos definir una funcion que sea no convexa cuando optimicemos 
    en regresion logistica usamos L(Y^,y)=-(y *log(y^)+(1-y)*log(1-y^))
        Si y=1 entonces L(y^,y)=-log(y^)    , queremos que y^ sea largo (no puede ser may q 1)
        Si y=0 entonces L(y^,y)=-log(1-y^)  , queremos que y^sea chico (no puede ser menor q 0)
        
La funcion de perdida L se define sobre un solo ejemplo        
    Definimos entonces la funcion de coste J para ver q tan buen desempeño sobre todo el cjto de entr
    J(w,b)=1/m * sum L (y^,y) ; aplicado a cada training example 
    