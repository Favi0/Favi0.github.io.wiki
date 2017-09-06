* ### Local Binary Pattern

EN el video anterior vimos que los ingredientes de un clasificador son
    Los descriptores de la ventana q hemos de clasificar
    La frontera en el espacio del descriptor q nos permiten distinguir los objetos de interes

Vamos a ver un descriptor conocido como Local BInary pattern 
    Para cada pixel de una imagen , en otra se va a tener un codigo asociado de los posibles valores 

LBP
    Tiene distinas invarianzas  
        Cambios monotonicos del nivel de gris
        Traslacion
        
Algoritmo LBP
    Suponemos una imagen
    nos paramos sobre el pixel central
    Se define una vecinidad del pixel comparando los niveles de gris del pixel central
    Los numeros que se ven en el ejemplo son los niveles de gris del pixel
    Se define un orden arbitrario para recorrer los pixeles vecinos,pero se debe respetar siemrpre
    
    SI EL VALOR DE GRIS DEL VECINO ES MAYOR O IGUAL Q EL VALOR DEL GRIS DLE PIXEL CENRAL
        Le asigno un 1
    CASO CONRTARIO
        Le asigno un 0
    
    Obtenemos una serie de 1 y 0s , osea un numero binario que en este caso es 1 byte al tener 8 vecinos
        Lo traducimos a un codigo decimal que es el valor LBP del pixel central
    
    Pasamos de un valor de la imagen original a uno de mas alto nivel
        Que informa la relacion del nivel de gris q habia en la img original con los niv de gris de los vecinos
        Ambos van de 0 a 255
        
![](https://k60.kn3.net/8/D/9/7/6/2/8B3.png)
        
Podemos entonces poner una imagen de entrada
    Y producir una imagen de salida donde cada pixel tenga su codigo LBP
        Mediante un barrido de la imagen
    En los bordes de la imagen hay problemas al no tener los niveles de gris de sus vecinos
        El procedimiento dependera de la aplicacion
            Suponemos que los niveles de gris son iguales 
            O ignoramos la existencia del gris
        
![](https://k61.kn3.net/B/4/3/D/4/5/EE7.png) 
        
Los LBP se definieron para definir texturas
    El LBP se define para imagenes de niveles de gris
    Para arreglar este problema , las imagenes RGB Se tranforman en imagenes grises
    
Para describir las imagenes se utiliza un histograma normalizado de las imagenes LBP
    
![](https://k61.kn3.net/A/8/4/6/F/A/933.png)
    
    La idea es obtener un descriptor de 256 dimensiones
        Y poder poner un hiperplano que separe los casos de una imagen , con los de otro
        
LOs LBP son invariantes a los cambios monotonicos de nivel de Gris
    Si cojo una imagen y le aplico una transformacion , el LBP Sera exactamente el mismo
    Ya que hago comparacion entre vecinos 
    
LOs LBP son invariantes a la traslacion
    Los LBP se trasladan simplemente 
    Como los patrones son locales , no se ven afectados por este tipo de transformaciones globales
    
* ### Local Binary Pattern Uniforme        

Existen variantes para calcular el codigo LBP

    Definicion de vecindad
        Para calcular el codigo LBP de un pixel, hay que compararlo con los de sus vecinos
            Pero quienes son sus vecinos? podemos considerar otras vecindades
                Ej circunferencias de un cierto Radio R 
                    A lo largo de ellas podemos considerar distinta candidad de puntos
                Surgen consideraciones como que un punto de la circunf no se corresponda con los pixeles de la imagen y para saber su nivel de gris haya tener q usar algun tipo de ionterpolacion con los pixeles q le rodean
                
    Comparacion de vecinos
        Para calcular el Cod LBP de un pixel primero consideramos el nivel de gris de dicho punto
            Lo llamoamos Gc
        Para calcular los vecinos hay que asignar un bit segun si su nivel de gris Gv :
            1 SI Gv-Gc >= T
            0 caso conrtario
            Donde T es el threshold o umbral
            
Otra variante de los códigos LBP corresponde a los LBP Uniformes
    Antes trabajamos con codigo LBP q va de 0 a 255 (256 posibles valores)
    Se ha visto q a la hora de calcular LBP en img reales hay patrones q tienen muy poca prob de darse
        Entonces se decide reducir el numero de patrones a aquellos q aparecen con regularidad
            Se define una medida de uniformidad U
                U=N°de transiciones de 0 a 1 o de 1 a 0 en la repr binaria del codigo LBP
            
            Ejemplo 0 si el nivel de gris de este pixel era menor q el del pixel central
                    1 si el nivel de gris de este pixel era mayor q el del pixel central
            Cuando paso de 1 a 0 o de 0 a 1 hay una transicion U
            
![](https://k60.kn3.net/A/E/3/5/F/8/579.png)
    
    En si mismo los patrones uniformes se definen de la sgte manera 
    Los patrones cuyo valor de U=0 o u=2
        Se les asigna un codigo nuevo , el cual es indif mientras mantengamos el criterio
    
    Al resto de los patrones q no sean 0 ni 2   
        Se les asigna el mismo codigo para todos , igual arbitrario ,pero el mismo para todos
        
![](https://k61.kn3.net/8/E/D/3/3/3/4C6.png)
    
    Pasamos de 256 patrones de LBP normal a 59 patrones
        58 patrones son de aquellos q tienen U=0 o U=2 Y el 1 se lo reserva para el resto de patrones ( los q U no es 0 ni 1 )
        
Ejemplo de LBP vs LBP uniforme

![](https://k61.kn3.net/A/6/6/C/A/0/70B.png)
    
Intuicion del LBP Uniforme

![](https://k61.kn3.net/F/8/9/C/C/D/35B.png)
    
    Partimos de una imagen q muestra un patron repetitivo q se reptie de forma regular
    OBservamos el histograma del codigo LBP de la imagen y nos fijamos de un cierto rango
    (en cada caso los q estan resaltados en rojo )
    Si buscamos en la imagen original que pixeles tienen un codigo LBP uniforme q cae en dicho rango
        Vemos que se corresponden con las zonas pintadas en rojo de las imagenes de arriba
            Primer rango los bordes
            Segundo rango los rellenos
            Tercer rango las esquinas 
    
* ### Histogramas LBP

Como se utilizan los codigos LBP para los detectores de ventana que posteriormente clasificaran

Para una imagen dada por ejemplo de 64x128
    Se aplica el LBP Uniforme a cada pixel 
    Se define un descriptor X de la ventana mediante un vector de caracteristicas LBP
        cada componentes es un codigo LBP de un pixel 
        dimension del descriptor 64x128=8192
    
![](https://k61.kn3.net/7/0/9/9/E/B/5A5.png)
    
    El problema de este descriptor es que dada 2 ventanas casi iguales con el mismo contenido
        Los codigo LBP de la misma zona , ej la cabeza iran a parar en distinats partes del vector
        Aunque son los mismos 
    
    Para resolver esto se suelen usar Histograma
    Al usar LBP uniforme, hay 59 entradas 
    Pasamos de 8192 dimensiones a 59
    
![](https://k61.kn3.net/8/2/7/D/C/3/0A7.png)
    
Lo que nos interesa es que los descriptores de histoggrama que corresponde a algo sea dif a otra cosa
    Ej descriptores/histogirama de ventanas q corrsp a  personas sean diferentes a ventanas que contienen fondo o no continene personas
    
    Si tenemos otra ventana con otra persona dif queremos que su correspondiente ventana con LBP U
        Sea similar al de las otras personas
        
![](https://k60.kn3.net/4/A/E/3/0/3/9A5.png)
        
EL problema es que este descriptor no es lo suficientemente descriminativo

    Si a una imagen la divido en 2 horizontalmente y la coloco al reves 
    
![](https://k61.kn3.net/D/E/7/F/6/3/E85.png)
    
    los histogramas LBP seran muy parecidos salvo en la zona de la dvision que no es ni el 1%
    
    ES decir es invariante a la traslacion como sabemos
    No es un buen descriptor si la parte superior de la img  izq es "igual" a la sup derecha aunque no lo sean
    
![](https://k60.kn3.net/B/3/E/4/0/1/48E.png)
    
Para solucionar este problema , lo que se hace es dividir la ventana en bloques

    Se hace 1 histograma para cada bloque por separado
    El descriptor de toda la ventana consiste en concatenar todos los histogramas
    Si tenemos N bloques , la dimension del descriptor de la ventana sera Nx59
    
![](https://k61.kn3.net/9/D/4/7/1/D/C79.png)
    
    Si ahora comparamos con la imagen invertida anterior utilizando la misma tecnica
        Vemos que los histogramas de cada zona correspondiente son muy dfierentes entre si
        Los descriptores son diferentes
        
EStos son histogramas son histogramas normalizados

    Cada entada tiene un valor entre 0 y 1 , la suma de todas las entradas nos dara 1
    Cuando tenemos un histograma dividido en bloques cada normalizacion se hace para cada bloque

Para tener descriptores por blouqes mas robustos se añade cierta redundancia entre bloques

    Es decir podemos tener bloques solapados
    Tenemos mas dimensiones que nx59
    Pero es mas discriminativo y robusto a desplazamiento de contenido 
    
![](https://k61.kn3.net/D/6/D/3/B/D/3B4.png)

* ### Regresión logistica: Clasificación(I)

Para clasificar las ventanas de una imagen se necesita
    Un descriptor de la imagen
    Una frontera en el espacio del descriptor
    Con estos 2 ingredientes se puede formar un clasificador

Con una funcion logistica podemos definir un clasificador

    Se trabajará con fronteras lineales
    En un espacio bidimensional tendremos una linea
    En el tridimensional tendremos un plano
    N dimensional tendremos un hiperplano
    
![](https://k61.kn3.net/6/C/3/4/1/D/1FE.png)
    
    W será el modelo con las componentes de cada dimension de R-1
    X Será el descriptor, su primrea componente es 1 para poder escribirla como producto escalar
    
Ejemplo

![](https://k60.kn3.net/A/5/9/0/8/3/729.png)
    
Si nos dan ciertas ventanas con descriptores x 
    Dependiendo del signo de de W'x (frontera)
        Diremos si una ventana tiene un fondo
        O tiene peatones
     
     Se puede asumir cualquire umbral T para la frontera no necesariamente debe ser 0
        
Un problema es que este modelo viene de un proceso de entrenamiento 
    Nuestro primer modelo se puede haber aprendido con una serie de ejemplos
        Tendremos que reaprender si tenemos nuevos ejemplos distintos
        El Umbral T puede que haya que reajustarlo (esto no es adecuado)
        
Para evitar tenre que estar reumbralizando
    Se define una version suave del producto escalar y hacer el umbral sobre esa version suave
    Para ello usamos la funcion sigmoidea o logistica
    Se usa la funcion logistica sobre el producto escalar del descriptor
    Cuando y tiene a infinito , la funcion logisitca tiene 1 , a menos inifnito tiende a 0
    Cuando vale 0 la funcion logistica devuelve 0.5
    
![](https://k60.kn3.net/E/A/C/A/4/3/09F.png)
    
    Lo q esperamos haciendo esto es que si nos cambia el modelo y ese cambio no es muy grande
        Podamos poner el mismo umbral , o almenos podemos interpretarlo mejor ya q el umbral es de 0 a 1
        
* ### Regresión logistica: Entrenamiento(I)

Recordando

Tenemos un clasificador q depende de un modelo w y un umbral T , cuya entrada es un descriptor 
    Queremos decir si la ventana tiene un objeto q nos interesa , ponemos un 1 
    No lo contiene , devuelve un 0
    
    Nueva notacion 
    
![](https://k61.kn3.net/F/8/6/E/2/3/6B3.png)
    
        Hw(x)= Logistic (w'x) = 1/(1+e^(-w'x))
        
    Luego de definir algun valor umbral nos queda definir
        ¿Que valor de w usar?
        Usamos el aprendizaje automatico
        
Aprendizaje automatico

    Partimos de un conjunto de entrenamiento con n muestras
    Cada muestra tiene 2 componentes
        La primera componente x'j es un num en Rn y corresponde al descript de una ventana q estamos usando para realizar el entrenamiento por lo q al final usamos n ventanas de entrenamiento
        Se trabajara con la notacion (1,x'j) para poder usar la transpuesta del prod escalar w'X
        
        La segunda componente de cada muestra es la Yj que es una etiqueta 
            NOs dice , si el descriptor correspondiente corresponde al obj que nos interesa
                En ese caso Y=1
            Caso contrario no contiene el objeto que nos interesa
                Entonces Y=0
                
    Lo que queremos hacer entonces es , dado un conjunto de entrenamiento 
        Obtener un modelo
        NO cualquier modelo , sino el que minimiza el coste de equivocarse al clasificar las mustras
        
![](https://k61.kn3.net/F/A/E/9/3/1/690.png)
        
A este proceso de entrar el cjto de entrenamiento y devolver el modelo
    Se conoce como regresion logisitica
    
¿Que quiere decir equivocarse al clasificar?
    Por un lado tenemos la etiqueta de la muestra
    POr otro lado si tenemos un cierto modelo y le aplicamos la funcion logistica
        Nos devuelve un numero Yj e [0,1]
    
    Entonces la resta de la etiqueta menos el valor q devuelve la funcion logsitica 
        Nos informa que tan bien lo hace 
        Lo elevamos al cuadrado para tener una funcion de coste cuadratico
        
    Hay q considerar todas las muestras 
        Se suman el coste de cada muestra
        SE lo divide por el numero de muestras
        
    Entonces queremos enconrtar el modelo que minimice dicha expresion   
    
![](https://k60.kn3.net/5/9/8/4/7/8/8DD.png)

Entonces queremos minimizar la funcion de coste
    Nos queda utilizar un metodo de optimizacion para encontrar el min de la funcion
        Apartir de un cierto valor inicial del modelo y unas ec de acutalizacion
            Las aplicamos a las ec iterativamente hasta llegar a la solucion
            Queremos llegar a obtener funciones convexas
        
    Nuestra funcion cuadratica de coste no es convexa por lo que podemos acabar en distintos min
        Muy dificil llegar a la solucion optima 
        
![](https://k61.kn3.net/1/A/B/E/8/5/6C9.png)
       
POr este motivo en lugar de utilizar esa expresion cuadratica para medir coste 
    Usamos otro tipo de coste
    Se define el coste de la estimacion respecto de la etiqueta
    
    Si la etiqueta tiene valor 1 el coste es -ln(estimacion) 
    Si la etiqueta tiene valor 0 el coste es -ln(1-estimacion)
    
![](https://k60.kn3.net/0/9/0/9/C/5/14E.png)

Para definir la neuva funcion de coste se utiliza una version mas compacta

    -(y ln(Yest)+(1-y)ln(1-Yest))
    
![](https://k60.kn3.net/2/C/C/1/F/5/759.png)
    
    sumando todas las mustras obtenemos una funcion de coste convexa al modelo 

* ### Regresión logistica: Aprendizaje(II)     

UN clasificador de ventanas se basa en una frontera del espacio del descriptor de esas ventanas
    Las fronteras quedan definidas por un cjto de parametros q llamamos modelo
    Esos modelo se pueden aprender , como por regresion logistica
    
Vimos una funcion de coste que tenemos que minimizar

Recordamos que
    Queremos aprender un modelo w a partir de un cjto de m muestras S
    Cada muestra estara asociada a una ventana de entrenamiento
    La j-esima muestra de entrenamiento tiene 2 componentes: (Xj,Yj)
        Xj e Rn+1 es el descriptor de la ventana j
        Yj e [0,1} es la etiqueta de esa ventana
    Definmos la H como un modelo que acepta un descriptor como parametro
        Y devuelve la funcion logistica del prod escalar del modelo y el descriptor

El proceso llevado a cabo para hacer la minimizacion de la funcion de coste 
    NOs devolvera el modelo que buscamos 

21

La funcion de coste mide el error q se comte al clasificar las mustras de entrenamiento dado un cierto modelo
    Es una funcion convexa respecto al modelo
    
Como es una funcion convexa , podemos utilizar un algoritmo llamado descenso del gradiente
    Para una funcion de 2 variables 
        EL gradiente tiene 2 componentes las derivadas parciales de la f respecto a las variables
    
    Definimos planos paralelos entre si 
        Uno de ellos es el eje de coordenadas de la imagen x1 y x2
        Si considero la interseccion de ese plano con la funcion obtenemos una circunferencia en este caso
        La interseccion de estos planos con la funcion es lo q se conoce como curvas de nivel 
        Podemos venir a 1 de estas currvas de nivel situandonos en un pto y preguntarnos por el gradiente de la funcion en ese punto
        El gradiente viene dado por 2 magnitudes , a donde apunta una flecha o componente (direccion) y el otro es la magnitud de esa flecha 
            La direccion es perpendicular a la curva de nivel en ese punto
            La magnitud corresponde a cuanto cambio la funcion esa direccion
        El gradiente apunta siempre a la dir de maximo cambio local de la funcion 
        
Nos interesa dar un salto en la direccion contraria al gradiente 
    Seria como situarse en un cierto punto de la ladera y dar un salto hacia abajo
        Llegando a otro punto y dando otro salto hacia abajo
        Hasta llegar al minimo local 
        
22      

Algoritmo descenso del gradiente
    A priori no sabemos como es la funcion de coste en su totalidad
    para descubrirlo necesitamos el gradiente de la funcion de coste 
        Y partir de un cierto punto , es decir en un instante 0 tener un valor inicial del modelo
        Partiendo del valor inicial del modelo , le restamos el grad de la fcion de coste en ese valor inicial
            
    Tenemos un proceso iterativo hasta un pto de convergencia
        ACtualizamos en el instante K los valores de las componentes del modelo 
            A partir de los valores q habia en el instante anterior (K-1) Y el grad que habia en el instante anterior , o derivadas parciales de la fcion de coste en el instante anterior
     
23

    Como la funcion es convexa da igual de donde se inicie ya q siempre se convergera al minimo

Se puede introducir un numero aleatorio alfa 
    Conocido como velocidad de aprendizaje 
    COntrola los saltos , si esta entre 0 y 1 acortaremos los saltos q corresponden al modulo del gradiente 
    Si es mayor q 1 , los agrandaremos
    Podemos controlar 2 situaciones
        Casos en q la fcion de coste sea muy plana y por tanto intentar llegar al min local a base de saltos nos coste muchas iteraciones
        Caso contrario donde los gradientes son muy grandes y esto provoque dar saltos de una ladera a otra de la funcion de coste , costandole converger (aca conviene un alfa pequeño) 
        
    NO sabemos cual es el mejor alfa
        Usamos el cross-validation
        
Para utilizar el algoritmo necesitamos saber las derivadas parciales de la funcion de coste
    La cual es igual a la funcion logistica menos el valor Yj , multiplicado por Xj
        Promediado en M casos
    
24    