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

**Imagen Integral **

Imagen Integral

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
