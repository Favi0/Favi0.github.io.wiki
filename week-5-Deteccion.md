**Caracteristicas de Haar**

* Son las q se utilizan en el detector de Haar

    Se obtienen despues de aplicar por toda la img un monton de filtros.

    Los filtros de Haar son combinaciones de rectangulos adyacentes hor o vert

        Los rectangulos en negro dan contribucion positiva al resultado final
        Los rectangulos en blanco dan contribuc negativa al resultado final
    
    Al aplicarlo en una region de una imagen 

        el resultado final es la diferencia entre la suma de los px entre zonas 
        negra y blanca (suma de intensidades de los px )
        
        img1
        
        Este valor puede ser normalizado en el valor de la ventana del filtro
            para lograr invarianza en el cambio de los objetos
        
        La aplicacion de otros filtros en otras zonas de la img
            nos permite detectar cambios de contraste en esa porcion
        
* Los filtros realizan dif de intensidad entre px vecinos en ambas direcciones
    obtenemos resultados similares al calculo del gradiente q vimos antes
    
    img 2
    
    El filtro de 4 cuadros se concentra en cambios en la dir diagonal como pued
    verse
    
    al aplicar filtros mayores podemos ver cambios de contrastes a escala mayor
    como el del tercer filtro de la img2
    
* Cada uno de estos filtros basicos se va a aplicar en TODAS las posibles escalas
    tanto en la dir horizontal como vertical q sea posible aplicar dado el tam de la img
    
    3
    4
    5
    6
    
    en este ejemplo en la dir horizontal se aplican las 4 escalas 
    
    EL TAMAÑO DEL RECTANGULO NEGRO DEBE SER SIEMRPE = AL DEL RECT BLANCO
    
    Para esta img se pueden aplicar contando horizontal y vert 16 escalas 

        4 en la dir horizontal y 4 en la dir vertical
        
        7
        
    Cada escala se aplica en todas las posiciones posibles de la img 

        El resultado de aplicar cada filtro en cada escala y posicion 
            es una caracteristica de Haar

        La descripcion global de la img es la concatenacion de todas las caract

    Podemos deducir que la dimension del descriptor sera muy elevada
    
    8
    9

* El conjunto de filtros basicos visto hasta ahora se puede ampliar 
    obtenemos un mejor rendimiento 

    Se pueden obtener haciendo rotacion a los filtros basicos vistos

        Podemos detectar caract a 45 grados y no solo en dir h y v
 
    Otros filtros se añade modificando los q ya teniamos 
    
    10
    
    Esto va a suponer ademas de mejorar el rendimiento , una mayor dim del descriptor 



**Imagen Integral**

Introduciremos el concepto de img integral


    es una manera de poder calcular cada caracteristica de forma eficiente
    el calculo de un numero elevado de caracteristica dejara de ser un prob
    
    La imagen integral es una transformacion de la img original
        nos dara una nueva img del mismo tamaño
        el valor de cada px sera la suma de todos los px de la img original
            situados a la izquierda y arriba en la img 
            
    nos permitira calcular rapido la suma de intensidades de cualquire rect en la img
    
    11
    
    El calculo de la img integral se puede realizar de forma eficiente 
        de un solo recorrido por toda la img 
        
    El valor de cualquier pixel en la img integral se podra calcular con la expresion:
    
    12
    13
    14
    
    La img integral nos permite calcular en tiempo constante la suma de intensidad de
    cualquier subventana de una imagen 
        ESTO ES LA BASE DE LSO FILTROS DE HAAR!!
        
    15 
    
    para una imagen , calcular una zona especifica se reduce a 3 sumas 
    
La imagen integral se puede aplicar alos filtros extendidos 

    Se puede calcular imagen integral a 45 grados
    La suma de cualquier rectangulo rotado se podra calcular exactamente igual
    
    16
    
    17
    
El concepto de img integral se puede aplicar a cualquier otro descriptor q acumule 
    valores en zonas rectangulares de la imagen 
    
    Como ejemplo puede ser el descriptor HOG 
    
    18
    
    Para cada celda, el valor de cada de uno de los intervalos del histograma 
        se puede calcular usando la img integral 
        tomando como valores de referencia los 4 puntos q nos definen los extremos
        en ves de sumar intensisdades de px , sumaremos magnitudes de gradiente 
        el paso de interpolacion espacial no se podra incluir 
            pierde robustez.. 
            
    19 

**ADABOOST**

El detector que vamos a ver se basa en generar un conjunto muy elevado de caract de Haar
    Adaboost nos va a permitir tratar de forma eficiente con el num elevado de caracteristicas
    durante el proceso de aprendizaje para acabar con un clasificador robusto q utilice solo
    un subcjto de estas caracteristicas
    
    Adaboost no se basa de optimizar de forma explicita los parametros q se obtienen de una funcion
    como el caso de la regresion logistica/SVM q nos permite separar ejemplos + de -
    
    La idea de adaboost es q la frontera de clasificacion no se encuentra a partir de una f parametirca
    sino como resultado de combinar un cjto de clasificadores muy simple
        El rendimiento individual por separado de estos clasif simples no sera muy elevado
            Solo tiene que ser ligeramente mejor que los q nos daria una clasif aleatoria
        
    Para aprender estos clasificadores , el peso q se dara a cada ejemplo sera diferente
        Dependera de los pasos de clasificacion q se aprendieron hasta ese momento
            Para cada clasificador simpel q se va a aprender 
                Se va a incrementar el peso de aquellos ejemplos mal clasificados anteriorm
                Se va a disminuir el peso de los ejemplos bien clasificados 
                
        De esta forma se fuerza a los clasificadores simples a centrarse en los ejemplos q 
        no hemos sido capaces de clasif en los pasos anteriores y de esta forma aumentamos la
        variedad de clasif 
        
    20
    
    Los clasificadores simples se van a combinar en un clasificador global
        Tomando las fronetras de decision aprendidas antes en cada clasificador
        La zona donde la mayoria de los clasif simples nos dan clasif positiva
            quedan etiquetas como zona positiva
        Las zonas donde la mayoria de los clasif simples nos dan clasificac negativa
            quedan etiquetas como zona negativa 
            
    Entonces obtenemos una frontera que no es lineal como en la reg log o SVM   
        q nos permite separar perfectamente las muestras pos de las neg 

Clasificador Debil

EN la terminologia de Adaboost , cada clasificador simple es lo que se denomina un clasif debil
    POdra tomar diferentes formas
    Arbol de decision binario de profundidad 1 
        se calcula una funcion de caracteristica para cada img de entrada 
            se planta un umbral para decidir los ejemplos pos de los negativos
                con un parametro alfa para distinguir de la funcion inversa  
            nos da como resultado un clasificador 
            
    21
    
    Cada clasificador debil se basa en una unica caracteristica de Haar 
        Significa q esta fcion de caracter de la img va a ser el resultado de evaluar un
        filtro de haar en una pos y ocn una escala determinadas
    
    Fijada la caracteristica , los parametros q nos determinan la decision son 2
        el umbral , y el signo de la decision
        para fijarlos hay q analizar de forma exaustiva todos los valores posibles del umbral
            para acabar seleccionando el q tengau n error de clasif minimo 
            
    22
    
    Ej podemos ordenar las muestras de entrenamiento en funcion del valor de la caract de haar
        una vez ordenada evaluamos todos lso valores posbles del umbral , calcular el error de clasif para cada uno de ellos y seleccionar el que tenga un error minimo
        
    El error relativo se puede calular sumando el peso de cada jemplo mal clasificado
        y divdiendo en el num total de ejm    
        
    Asi, vamos evaluando todos los umbrales moviendo la frontera de dec hacia la derecha
    
    23 
    24
    
    Luego de evaluar todos los umbrales posibles a la derecha 
        vemos q el umbral con menos error es el de umbral=40 y e=33%
      
     25
     
     
Seleccion de caracteristicas


    En una img vamos a calcular muchas caracteristicas de Haar
    Adaboost nos ayudara para seleccionar las mas relevantes
    en Cada iteracion vamos a entrenar un clasificador debil diferente para cada caract de Haar
        Cada clasif debil se entrenara igual que antes
            ordenar la muestra en funcion de la caracteristica 
            seleccionar el umbral q nso da menor error de clasif 
            
    26
    
    De esta forma cada caracteristica nso dara un clasif diferente, cada uno con un error diferente
    
    Al final como resultado de la iteracion del proceso de aprendizaje 
        nos quedamos con el clasificador debil asociado a la caracteristica q tenga un error minimo
        
    De eseta forma a la vez q aprendemos los parametros de un nuevo clasif debil
        tambien estamos seleccionando una unica caracteristica de haar de las muchas a disposicion
        
Ponderacion de los ejemplos de aprendizaje

    Despues de aprender cada nuevo clasificador se deben actualiar los pesos
        Adaboost es un proceso iterativo,en cada iteracion se aprende un clasif debil
            el peso se actualiza en funcion del peso en la iteracion anterior y de un favor 
            de actualizacion q dependera del error de clasif del ultimo clasif debil aprendido
            Podemos suponer que ese error sera siempre menor a 0.5
                al considerarse mejor q un clasif aleatorio
    27            
            En los casos q haya error de clasificacion , el factor sera mayor a 1 
            En los casos q haya buena clasificacion , el factor sera menor a 1
        
    
Combinacion de clasifiacodres debiles en un clasif global fuerte

    Adabost en un proceso iterativo
    el numero de iteraciones se fija con la variable T 
    
    28
    
    El clasificador final es el signo de la suma de todos los clasificadores aprendidos 
    al final del numero de iteraciones T por un factor de ponderacion alfa
    