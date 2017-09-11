### HOG - Calculo del Gradiente 

    Hog es un descriptor de imagen 
    Utiliza el gradiente en cada uno de los pixeles como informacion basica
    
Gradiente

![](https://k61.kn3.net/9/1/2/9/5/C/F13.png)
    
    Cambio en la intensidad de la imagen en una cierta direccion 
        Aquella direccion donde el cambio de intensidad es maximo
    Se calcula para cada pixel de la imagen 
    Queda definido por 2 valores
        La direccion donde el cambio de intensidad es maximo
        La magnitud del cambio en esa direccion
        
    Para cada pixel , estos 2 valores nos permiten distinguir distinas situaciones de la config local 
        en relacion al cambio de contraste y a la forma local 
    Nos permiten distinguir distintos pixeles
        Los gradientes pueden tener misma dir pero distinta magnitud por ejemplo
    
Calculo del gradiente

![](https://k60.kn3.net/F/A/8/F/7/0/E69.png)

    El gradiente se puede calcular de formas diferentes
        En HOG se calcula a partir de la dif de intensidad de los pixeles vecinos en direcciones
            Vertical
            Horizontal
            
    Ejemplo tenemos una imagen I donde hemos representado en cada pto el valor de intensidad de gris
        queremos calcular el gradiente en algun punto (x,y)
        Empezamos calculando la diferencia en la dir horizontal de X 
            es la dif de intensidad entre el pixel situado a la derecha menos el de la izquierda
            dx = I (x+1,y) - I (x-1,y)
            Igualmente se puede calcular la diferencia vertical
                Dy=I(X,Y+1)-I(X,Y-1)
        para cada pixel de la img se pueden calcular 
            nos dan informacion local alrededor de ese pixel 

![](https://k60.kn3.net/4/A/8/B/3/D/78F.png)

A partir de las diferencias en horizontal y vertical
    se pueden calcular las orientacion y magnitud global del gradiente
    pasamos estos valores al eje de coordenadas 
    
        definimos un vector
            el vector gradiente para un determinado pixel
            podemos calcular la orientacion del gradiente en ese punto
                el angulo que forma el vector con el eje horizontal
            y la magnitud del gradiente en ese punto
                se calcula con pitagoras 
                
Esta informacion de cada pixel de la imagen nos da una inform global de la imagen

![](https://k60.kn3.net/5/3/A/A/5/C/A10.png)

    Podemos tener valores altos en cada pixel situado en la silueta de la persona
        mayor cambio de intensidad en la dir horizontal
    O en los cambios de ropa
        mayor cambio de intensidad en la dir vertical
        
    Combinamos ambas imagenes con la formula de pitagoras
        Obtenemos la magnitud global del gradiente para cada pixel de la imagen
    Tambien podria usarse la orientacion del gradiente como descriptor para distinguir
        entre distintos objetos 

¿Que pasa si tenemos img en color?


    En el descriptor HOG el color se trata priorizando aquel color que domina de forma local
    para cada uno de los pixeles
        Esto se consigue calculando para cada pixel de la img , el gradiente en los canales R G B 
            Una vez calculado los 3 canales por separados se toma para cada pixel
            aquel gradiente de aquel canal con una magnitud mayor

### HOG: Cálculo de los histogramas            

Vamos a ver como la informacion del gradiente local a c/u de los pixeles
    se puede agregar en forma de histogramas calculados en diferentes areas de la imagen
    en un video posterior veremos como combinar los histogramas para obtener el descriptor HOG
    
![](https://k60.kn3.net/C/5/7/9/E/8/5DA.png)

Sabemos que el gradiente nos proporciona informacion sobre los cambios de intensidad en la img

    Sabemos que en cada pixel el gradiente se caract por su magnitud y su orientacion
    Como se ve en la imagen , el gradiente nos permite obtener info valiosa sobre la forma de un obj
        ya q valores altos en la magnitud del gradiente se corresponden con el contorno de los objetos
        la orientacion del grad nos proporciona informacion sobre la forma del contorno
            ademas esta es invariante sobre la localizacion del objeto en la img 
            
    El problema con esta repr a nivel de pixel con el gradiente
        es que dificilmente se puede utilizar en un clasificador de deteccion de objetos
            ya que gralmente un clasif requiere como entrada una represent global de la imagen
                de una dim fija
        ademas esta representacion a nivel pixel puede ser sensible a variaciones
            tanto en la forma como en la loc del objeto en la imagen
            
    Nuestro objetivo tanto a lo largo del video como del vide posterior
        sera convertir estas 2 informaciones locales del gradiente (para cada unod de los pixeles)
            en una representacion global de toda la img en forma de vector de caracteristicas 
                que captura la forma global del objeto
        
        Este descriptor global se conoce como HOG 
            Histogram of oriented gradients

![](https://k60.kn3.net/2/2/9/C/9/C/2D8.png)

    Para conseguir esta descripcion global de la imagen
        el descriptor hog actua en 2 pasos diferentes
        
        1) Divide la imagen en un numero fijo de celdas (de tam fijo )
            para cada celda se obtiene un histograma de las orientaciones de los grad en esa celda
        
        2) Se calcula los histogramas para todas las celdas
            y todos estos histogramas se combinan para obtener la representacion global de la img
                en forma de vector de caracteristicas
                
        a partir de estos 2 pasos , cada uno de los histogramas de orientacion permite capturar
            informacion de las orientaciones dominantes en la imagen
                q se corresponderan con lso valores altos en cada uno de los histogramas
        a su vez la representacio final al combinar los histogramas de las celdas
            captura informacion espacial de como estan idstribudos los gradientes en la img
            
![](https://k61.kn3.net/0/E/7/B/5/5/9CD.png)

Calculo del histograma de orientaciones en una celda (PASO 1)

    que aspectos hay que tener en cuenta para obtnener el histograma de orientacion asoc a cada celda
    
    el primer parametro que tenemos q fijar es el  TAMAÑO DE LA CELDA
        valores entre 6 y 8 px tanto en alto como en ancho pueden ser valores habituales
    
    otro aspecto a considerar es como se divide el rango de orientaciones en un n° de intervalo fijo
        La primera consideracion afecta al rango de orientaciones en si mismo 
            ya q podemos tomar la orientacion del gradiente con signo
                el rango de orientaciones ira de 0 a 360 grados
             o bien como supondremos en este ejemplo consideramos la orientacion del grad sin singo
                 el rango nos va de 0 a 180 grados
                     con esta seg opcion , dos gradientes con la misma orientacion pero sentido inverso
                se consideran equivalentes y quedan asig al mismo intervalo
        
        el segundo parametro a fijar es como se divide el rango de orientaciones
            en el ejemplo utilizamos una division en 9 intervalos ( habitual )
                cada intervalo agrupoa un rango de orientaciones de 20 grados
    
    Fijados los parametros para el calculo de histogramas
        cada uno de los gradientes de la celda con su orientacion y magnitud 
            quedara asignado a uno de los intervaloes en funcion de la orientacion del gradiente
            
            entonces cada intervalo acumula o queda asignado aquellos gradientes con
                orientacion dentro de los limites de ese intervalo , cada uno con una magnitud dif
                
        Finalmente , el valor de uno de estos interv en el histograma final se obtiene
            acumulando la magnitud de todos estos gradientes asignados al intervalo
            
![](https://k60.kn3.net/6/F/9/E/F/E/B70.png)

Este calculo del histograma se puede formalizar matematicamente 
    a partir de la expresion h(k)
    
    Si tenemos una celda q contiene un cjto de pixeles cada uno con ellos 
        con una orientacion y una magnitud
        
    Para calcular el valor de histograma en una determinada posicion K 
        el valor se obtiene como la suma o acumulacion de la mag de los gradientes 
            para todos los pixeles (todos los grad de la celda) 
            poderado por un factor que nos determinada la asoc del grad a dicho intervalo K
                este factor se definidra:
                de forma q para todos los gradientes cuya orient
                esten dentro de los limites definidos por el intervalo , vale 1
                
                para todas las orientaciones q esten fuera de los lim del intervaloe , vale 0
                
    ej si tomamos para K=4 , este factor de asignacion valdra 1 
        para aquellos grad que esten entre 60 y 80 ,q son los limites de dicho intervalo
        
![](https://k60.kn3.net/3/8/5/D/1/1/F47.png)

Este modelo de calculo de los histogramas de orientaciones
    parte del principio de asignar cada gradiente a un unico intervalo 
    es un modelo simple q puede presentar problemas como
    
        Gradientes con orientaciones muy similars han quedado asig a intervalos diferentes
            pequeñas var en la img de entrada acaben provocando var significat en la repr final
        
        Solucion: asignar cada pixel a los 2 intervalos mas cercanos , con un peso proporc
            a la distancia de la orientacion del gradiente a cada uno de los intervalos
            
    Para asignar un gradiente a un determinado intervalo K
        calcularemos la distancia entre la orientacion del gradiente y la orientaci del centro del intervalo 
        Esta distancia es la q se utilizara para calcular el factor de asociacion
            de un determinado gradiente al intervalo 
            Esta distancia se normaliza por el rango de cada intervalo del histograma 
                Si la distancia es cercana a 0 
                    el factor de asig ser acercano a 1
                si la distancia es cercana al rango del intervalo
                    el factor de asig sera cercano a 0 
        
        La utilizacion del maximo en laformula hace que la distancias q sean may al rgo del interv
            el factor de ponderacion sea 0 
            
    Entonces este nuevo factor de ponderacion se utiliza igual que antes para acumular magnitudes
        de todos los gradientes de la celda 
    
    Con esta nueva formulacion 
        conseguimso q cada gradiente contribuya no a un solo intervalo 
            sino a los 2 intervalos mas cercanos en funcion de su orientacion 
            
![](https://k60.kn3.net/1/B/0/6/8/5/75F.png)

![](https://k60.kn3.net/E/9/7/B/E/E/4BF.png)

El calculo del histograma , se repite para todas las celdas en q se divide la img 
    de forma que para cada celda tenemos su correspondiente histograma
        en este histograma ,acumulamos para cada intervalo
            la magnitud de los gradientes ponderados por el factor de asign
                de todos aquellos gradientes q estan dentro de la celda


![](https://k61.kn3.net/D/4/C/B/B/A/AB4.png)

Este esquema en el que cada gradiente contribuye unicamente al histograma de la celda q pertenece
    puede presentar el mismo tipo de problemas anteriores
    
    dos pix muy cercanos den la img pueden quedar asignados a celdas diferentes
    por lo q pequeños cambios en la forma o localiz del objeto pueden dar lugar a variac signif
        en la reps final
        ya que puntos q son equiv en la representacion del contorno del objeto
            contribuiran a histogram dif en imagenes dif
            
    Para solucionar se utiliza la misma estrategia de interpolacion q introducimos
        para la asign de las orientaciones
        cada pixel se asignara a las celdas mas cercanas con un peso prop a la dist del px al ctro de la celda
        para cada uno de los px podemos calc la distancia del px al centro en dir x y en dir Y
        
    estas distancias , en forma muy parecida a lo q hicimos para la orientacion
        se utilizan para calcular el factor de asignacion de cada pixel a la celda 
        normalizados por la distancia entre los centros de 2 celdas en la direccion x y la dir Y
        
    Estos factores de ponderacion de asignacion de un px a una celda un pixel en las dir x e y
        se combinan con el factor de asignacion de cada gradiente a uno de los intervalos
            q explicamos antes
    Por lo q obtenemos el peso final o ponderacion final q se aplica a cada mgnitudes de los grad
        dde todos los pixeles de la img 
        para acabar obteniendo el valor concreto del histograma , para cada intervalo 
        
![](https://k60.kn3.net/3/7/D/B/8/7/CE4.png)
      
### Cálculo del descriptor HOG

Vamos a ver como se obtiene el vector con la representacion final del descriptor HOG
    a partir de los histogramas de orientacion calculados en cada celda en q se divide la imagen
    esta representacion final se encargara de agrupar y ordenar los histogramas en forma de bloques
        similar al desciprot LBP

![](https://k61.kn3.net/0/2/7/D/D/C/1E7.png)
 
El punto de partida para obtener la representacion final del descriptor 
    son los histogramas de orientacion del gradiente q se calcula para cada celda
    uno de los objetivos de cualquiera descriptor
        es conseguir la max invarianza posible en aquellas variaciones en la imagen de entrada
            ya sean de iluminiacion , posicion , escala , aspecto ,etc
            
    vimos q al agrupar los grad en los histogramas se siguen ciertas estrategias 
        q nos permiten obtener ciertas invarianzas a la localizacion y aspecto de los objetos
        
    Cuando tenemos cambio de iluminacion en la imagen 
        la intensidad del gradiente cambiara 
            se veran reljeados en los valores del histograma
    
    para minimizar estas diferencias en la descrip de las imgagenes sera conveniente 
        normalizar los valores de los histogramas
            para lograr q la magnitud global del gradiente sea similar en ambas imagenes
            la normalizacion puede depender del ejemplo
                una normalizacion local adaptada a cada zona de la img
                por ello se introduce el concepto de bloque
                
![](https://k61.kn3.net/B/C/5/4/F/5/E38.png)

Un bloque es una agrupacion de varias celdas vecinas
    una config bastante habitual en HOG es usar bloques de 2 celdas horizontal y 2 vertical
    para cada bloque vamos a cojer los histogramas de cada celda
        los concatenamos para obtener el vector con la representacion del bloque
        
    La normalizacion de los histogramas de realaza a nivel de bloque
        es decir q se normaliza el vector resultado de normalizar todas las celdas
        la normalizacion se obtiene dividiendo cada uno de los comp del vector
            por su norma L2 ( raiz cuadrada de la suma de todas las comp al cuadrado )
                garantizamos q la mag global del vector sera 1
                minimizamos la diferencias debidas avar locales del contraste 
                el valor epsilon de la formula se introduce para evitar divisiones por 0 
                    en bloques donde la intensidad sea constante en todo el bloq
                    es muy pequeño
                    
![](https://k60.kn3.net/7/D/D/7/E/7/C5C.png)
![](https://k60.kn3.net/D/0/F/0/B/6/EFC.png)

Descriptor final
    Al igual que en el descriptor LBP los bloques se definen de manera que
        tengan un cierto solapamiento entre ellos
            la redundancia q se obtiene ayuda a conseguir un descriptor mas robusto ante
                deformaciones y variaciones en la forma del objeto
                
    habitualmente los bloques se colocan con una separacion de una sola celda  entre ellos
        tanto en el horizontal como el vertical 
    Entonces la representacion final del descriptr HOG se obtiene 
        concatenando la representacion normalizada de todos los bloques solapados 
        
![](https://k61.kn3.net/B/7/B/6/E/E/88D.png)
![](https://k61.kn3.net/3/F/C/1/7/0/8AE.png)

De esta forma , cada celda contribuye a la representacion final de varios bloques 
    tantos como , celdas tengamos en cada bloque 
        en este caso 4 celdas por bloque 
        
    A pesar que el histograma basico de la celda sera el mismo en todos los bloques
        como cada bloque aplicara una normalizacion diferente la cual depende de las celdas del bloq
        la contribuc del histograma a cada uno de los bloques sera entonces diferente
        
Resumen de parametros de la version final del descriptor

![](https://k61.kn3.net/0/B/8/F/1/C/675.png)

    Tamaño de las celdas
        junto con el tam de la img de entrada nos determina el num de celdas q se puede colocar
    
    Parametros q afectan como se cosntruyen los histogramas
        Si se utiliza gradiente con signo o sin signo
        numero de intervalos del histograma
        numero de celdas por bloque 
        
    Todos estos parametros nos acaban determinando en numero de dimensiones final del descriptor
        cuantos compoentens tiene el vector
    
    Se puede calcular como n=num_de_bloques*num_celdas/bloques*num_intervalos_Histogramas
    el resultado final depende del numero de bloques q podamos colocar en la imagen
        el numero de bloques se puede calcular en la dir horizontal y vertical con una formula
        