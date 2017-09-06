LA SEMANA PASADA NOS CENTRAMOS EN VER SI UNA IMAGEN TENIA O NO LOS OBJETOS Q NOS INTERESA

### Generacion de Candidatos- ventana deslizante 

En este video vamos a ver como se generan dichas ventanas

    Dada una ventana q tenemos colocada en una cierta posicion de la imagen 
        Supondremos q tendremos un paso en el eje de las x o eje de las columnas 
            Generamos una nueva ventana del mismo tamaño , pero desplazado en ese paso en el eje x
            Lo mismo vamos a hacer para el eje de las columnas o eje y 
        Asi pues tendremos un paso en x y un paso en Y
            Nos serviran para generar un patron de movimiento en nuestra ventana canonica
                A medida que el algoritmo avanza por las distinas ventanas que se van generando
                    El clasificador las clasifica como si tuvieran un peaton o no
                    
![](https://k61.kn3.net/0/5/8/4/E/3/91C.png)
        
UNa cuestion importante en la generacion de ventanas , es la de evitar calculos redundantes

    Ej si tomamos una ventana tendrmeos q calcular su descriptor para clasificarla
        Si tomamos otra ventana tambien tendremos q tomar su descriptor para clasificarla
        Pero estas 2 ventans pueden tener un cierto solapamiento
            Es decir que haya una coincidencia de zonas en la imagen
                Si no lo tenemos en cuenta , podemos calcular de forma redundante varias veces los mismos componentes del descriptor 
                Podriamos estar calculando repetidamente los codigos LBP de las zonas rsolpadas
                
![](https://k60.kn3.net/A/F/4/E/F/8/697.png)

Para evitar estos calculos redundantes , vamos a modificar la secunecia de procesamiento

    Supongamos que queremos utilizar descriptores basados en codigos LBP
    PAartimos de una imagen en color , la transformamos en intensidad (blanco y negro)
        y calculamos el codigo LBP de todos los pixeles de la imagen
            de esta manera , aplicamos el procedimienot de ventana deslizante a la img con los cod lbp 
            Entonces al modulo clasificador le llegan ventanas de la imagen con codigo lbp
            
![](https://k60.kn3.net/9/3/D/F/9/9/E36.png)
        
Otras cuestiones a tenre en cuenta en la ventana deslizante son

    La altura y anchura de la ventana canonica determina el tamaño al que detectaremos los obj
        Si queremos detectar peatones tendremos que utilizar ventanas de cierto tamaño grande
    Podemos redefinir regiones de interes (ROI)
        Ej decir q apartir de una cierta linea o fila de la imagen hacia arriba no podemos ventanas
        
![](https://k60.kn3.net/5/4/A/C/7/0/CC0.png)
        
Otros aspectos que tienen que ver con el aspecto canonico de las ventanas deslizantes en la fase de aprendizjae 
    
    Para clasificar objetos , necesitamos un modelo de esos objetos 
        Esos modelos se aprenden a partir de un conjunto de muestras
            El problema es que al generar el dataset de personas , las img pueden ser de tama distinto 
            Se debe hacer una interpolacion o reescalado de todas las ventanas de distinto tamaño
            Para algunos tipos de objetos como los peatones
                debemos dejar un margen alrededor de forma que las imagenes reescaladas contenga
                    no solo al peaton sino parte del fondo
                    
![](https://k61.kn3.net/4/E/8/9/B/6/DF8.png)
        
Como tenemos que cambiar la secuencia de procesamiento de una imagen para evitar calculos redundantes de ventanas 
    Podemos ir mas alla
    El descriptor de una ventana LBP consistia en una serie de bloques 
        para cada bloque extraiamos el histograma de codigos LBP
            concatenabamos todos los histogramas
                la concatenacion era el descritpor de la ventana
    
    Pero , si prestamos atencion podemos  buscar un paso en X y un paso en Y del algoritmo de v deslizante
        que nos permite aprovechar el calculo de los histogramas (ademas del calc del cod lbp )
        
La nueva secuencia   de procesamiento es esta

    Partimos de una imagen RGB , la transformamos en intensidad
        ahora no solo se calculan los codigos LBP de cada pixel de la imagen 
            sino tambien los histogramas de cada bloque de la imagen 
                de forma que cuando viajemos mediante el proc de ventana deslizante por la imagen
                    para cada ventana vamos a concatenar distintos bloques o histogramas LBP 
                        entonces al clasificador de candidatos le llegan descriptores
                            con un paso adecuado en X y Y ahorramos el calculo de histogramas redund
![](https://k61.kn3.net/F/F/4/D/5/6/D3B.png)
 
### Generacion de Candidatos- Pirámides

En el video anterior vimos como a partir de una img podemos generar distintas ventanas para clasificarlas
    Tienen un tamaño fijo canonico por lo que solo sirven para detectar objetos de un mismo tam
    
Veremos como detectar objetos de distinto tamaño que aparezcan en la imagen
    Como partimos d una vetana canonica q nos permite detectar obj que tienen el mismo tam q esa vtana
        Pero no otros , q puedan tener un tamaño mayor
        
Primero hacemos un barrido de la imagen utilizando un tamaño de ventana canonica
    Luego hacemos otro barrido con otro tramaños
  
![](https://k61.kn3.net/0/5/8/F/E/6/918.png)
  
Podemos utilizar 2 estrategias
    Escalar las ventanas ,o en realidad, los descriptores de las ventanas
        Con los filtros de Haar
    
    Dada una img original , ir produciendo imagenes reescaladas de esta , de menor tamaño
        de forma que aparezca como una piramide 
            tendremos 1 ventana canonica de tamaño fijo que desplzaremos por los niveles de la piramid
                Es decir ventana deslizante por esa piramide
                
Piramide con ventana deslizante
    NO se re-escalan las ventanas , se re-escalan la imagen 
        en lo que se conoce como piramide
        
    ademas de los parametros de la ventana deslizante , el paso en X y en Y    
    tendremos un parametro nuevo s^i
        si i=0 , corresponde a la img original
        s^i controla los niveles q habra en la piramide
        
![](https://k60.kn3.net/8/D/6/3/3/8/86D.png)
    
Ejemplo donde partimos de una imagen de 640x480 pixeles y un valor de s=1.2

    EN el sgte nivel del a piramide tendremos una imagen de 533x400 pixeles
    en el ste 440x333 y asi sucesivamente
    hasta llegar a un punto en el q tenemos una img que es demasiado pequeña
        ni siquiera la imagen canonica que recorre la piramide cabria en esa imagen 
    
    POr lo que en el ej tenemos 8 niveles de piramide 
    
    Ademas , a esta piramide hay que hacerla con un mecanismo que evite la introduccion de artefactos en las imagenes
    Para cada una de las versiones de la imagen , calcularemos su descriptor por pixel
    
![](https://k60.kn3.net/0/4/9/A/1/8/46A.png)
    
A la hora de generar la piramide de imagenes

    normalmente al nivel anterior de la piramide se suaviza
        y recien se aplica el escalado mediante un metodo q no genere artefactos
            de esa manera al subir en la piramide, las img no solo son mas pequeñas , sino 
                q estan suavizadas (aparecen desenfocadas)
                
![](https://k61.kn3.net/8/B/D/5/B/B/003.png)
    
Con este mecanismo , los objetos que estan lejos los vamos a detectar con nuestra ventana canonica en la base de la piramide 
    Los obj que estan cerca los vamos a detectar en la cima de la piramide

![](https://k60.kn3.net/D/4/0/4/C/6/D11.png)

Ejemplo 
    
![](https://k61.kn3.net/C/2/7/1/5/D/CE6.png)
    
    ES interesante considerar cuantas imagenes se generan con el mecanismo de piramides/ventana deslizante
    y por tanto cuantas ventanas tendremos q clasificar
    Suponemos el caso de una img de 640x480 pixeles
    y una ventana canonica de 64x128 pixeles
    suponemos q a la hora de hacer la ventana deslizante vamos a tener un desplazamiento 
        delta x=8 px, delta Y=8 px y s=1.2
        con estos parametros se van a generar 8077 ventanas a clasificar
        
    En la imagen original o base , se generan 3285 ventanas 
        en la sgte 2065
        ..
        en el nivel mas alto se generan 15   

### Generacion de Candidatos- Refinamiento

En videos anteriores vimos como generar ventanas a partir de una imagen
    para su posterior clasificacion conteniendo obj de interes
    vimos un mecanismo combinado de piramides y ventanas deslizantes
        como fruto de este mecanismo , para un mismo obj podemos obtener mas de 1 deteccion
            nos interesa tener solo 1
            
![](https://k61.kn3.net/0/3/6/0/7/6/251.png)
            
Las ventanas que detectan al objeto pueden estar a distintas escalas
    no queremos esto , solo queremos tener 1 sola deteccion por objeto de la escena
    es decir apartir de las detecciones en amarillo (pre-detecciones) en la img
        queremos obtener la deteccion roja(resultado finak)
     
![](https://k61.kn3.net/0/3/6/0/7/6/251.png)
     
Desde el punto de visto de la secuencia de procesamiento 
    El modulo de clasificacion de candidatos determina q una serie de ventanas 
        contiene los objetos q nos interesa
        existe redundancia y ventanas con el mismo objeto
        
    Por lo que el modulo de refinacion de decision eliminara la redunancia

El modulo clasificador usaba ventanas de tamaño canonico
    pero el modulo refinador lo que va a hacer es 
        utilizar la posicion real de esa ventana en la img original 
            por lo que unas seran mas grandes q otras
            lo que le importa al modulo es la posicion real de ventanas en la img original 
    
    para cada una de estas ventanas se va a considerar el valor de probabilidad segun el modelo 
        que asigno a cada una de estas ventanas el modulo de clasifiacacion
            los valores ya estan calculados
            ej si usamos regresion logistica para clasificar
                cada una de estas ventanas puede tener asociado un valor q les dio la fcion logistica
                Con esta informacion, lo que queremos hacer es pasar de estas ventanas predeteccion
                    a las detecciones finales donde tenemos solo 1 ventana por objeto
                    

Algoritmo de ejemplo Non-Maximum suppression( NMS)
    Supongamos una imagen donde detectamos personas con distinto numero de predetecciones
    
![](https://k61.kn3.net/6/F/1/6/E/2/2AA.png)
    
    1er paso: Ordenar esas predetecciones de mayor a menor valor segun su probabilidad que viene asignada desde el clasificador (ej Hw(x) ) a ese cjto de predetecciones la lllamamos P
    
    2do paso: Crear una lista o conjunto de grupos(clusters) que llamamos G y estara vacio inicialm
    
    3er paso: Repetir hasta que P este vacio (P!=0)
        Se coje la primrea deteccion del cjto P
            Se mira si solapa lo suficiente(ej 50%) con algun grupo en G
                Esto lo podemos hacer pq lo que recibe el modulo de refinacion son las pos reales de las ventanas en la img original
            
            Si no se solpala lo suficiente la primera predeteccion con algun grupo en G
                Se crea un grupo nuevo con la predeteccion en G 
            Se elimina de P en cualquire caso
            si hay un solapamiento , se elimina de P pero no se agrega a G
            
    4to paso: G contiene las detecciones finales   
     
![](https://k60.kn3.net/1/0/A/0/5/9/37B.png)
![](https://k61.kn3.net/4/6/5/E/D/6/633.png)
![](https://k60.kn3.net/A/0/5/4/F/B/7AB.png)
    
    Este algoritmo se conoce como Non-maximum supression(NMS)

### Anotación, Bootstrapping , aprendizaje activo 

Hemos visto q parte importante d un detector de objetos es la clasificacion 
    Los detectores se basan en modelos q aprendemos autom partir de un cjto de muestras
    inicialmente habra habido un proceso de adquisicion de datos
        obtenemos un conjunto de imagenes
        los objetos q nos interesa tenemos q anotarlos en esa ima imagen
            es un trabajo manual q se hace con una herramienta propia o q permita a traves de internt
            es un proceso cansado, subjetivo y sujeto a errores
            para evitar errores se pueden poner reestricciones como un tamaño min de ventana
            
![](https://k61.kn3.net/E/C/F/6/A/2/A79.png)
    
    Otra cuestion es q una vez q tenemos anotadas esas ventanas
        para algunos descriptores es conveniente tenerun marco rodeando a las personas
            se ha visto q esos detectores dan mejores resultados
                se pueden añadir de forma automatica 
![](https://k61.kn3.net/5/A/2/1/C/1/49A.png)
   
Para aprender los modelos que nos interesan necesiamos muestras negativas y muestras positivas
    cuando hablamos de anotar nos referimos manualmente anotar muestras positivas
        las negativas se obtienen automatica una vez q se anotaron las negativas
        en un caso tenemos un cjto de imagens de objetos q nos interesan
            ej peatones
                hemos anotado esos peatones con ventanas de una relacion de espectro fija 
                se pasaran a tamaño canonoco y se aprenderan sus descriptores y se aprendera un modelo
                
    a las muestras negativas las podemos generar aleatoriamente 
        deben cumplir q no se solapen con las muestras positivas o se solapen muy poco
            para q no se puedan considerar q el contenido de la ventan anegativa sea una persona
    Debemos anotar todas las muestras positivas para evitar q se clasifque mal
        para evitar estos problemas se usa un conjunto de imagenes negativas
            que son imagenes que no tienen nada que ver con personas 
            entonces ya no hace falta anotar todas las personas positivas
      
![](https://k60.kn3.net/0/D/6/C/E/4/37F.png)

Otra cuestion importante es que hay muestras q son mas importantes q otras
    Si tenemos un caso en que tenemos muestras positivas(verde) y negativas(rojo)
    queremos aprender la fronetra q las separa ej una frontera lineal
        Las muestras que estan mas lejos de la frontera son los casos "dificiles"
        Las muestras que estan cerca de la frontera son los casos "faciles"
    
    Queremos ahorrar el hecho de tener que muestrear todas las muestras
        si lo hacemos de forma aleatoria puede que se nos de el caso q no estemos cogiendo las mas importantes y q no esten cerca de la fronetra 
            nos genera una frontera cesgada
        
        Nos interesa obtener las mustras que rodean la frontera 
            para hacer esto vamos a utilizar 2 recetas
            BOOTSTRAPPING -> selecciona muestras negativas de interes
            Aprendizaje Activo -> selecciona muestras negativas , pero se lo utiliza para muestras positivas
            
            
BOOTSTRAPPING

![](https://k61.kn3.net/4/2/D/B/2/8/040.png)
    
    persigue que durante el proceso de aprendizaje de los modelos q nos interesa 
        se utilicen muestras negativas q esten cerca de la frontera , osea q sean muestras dificiles
        
        partimos de un conjunto de imagenes que contienen objetos q nos interesan (peatones)
        y otro conjunto de imagenes (llamadas negativas) q contienen objetos peatones 
            pueden ser una relacion 1:1 , por cada objeto peaton 1 muestra negativa 
            
    con estas ventanas positiva sy negativas lo que hacemos es pasarla a tam canonico
        calcular los descriptores correspondientes LBP
            utilizar esas muestras anotadas para realizar nuestro aprendizaje automatico del modelo
    
    A continuacion utilizamos estas imagenes negativas en una fase de DETECCION
        tendremos nuestro clasificador con un cierto umbral 
            utilizamos el mecanismo de piramide y ventana deslizante para realzar detecciones
                buscamos los Hard negatives o negativos dificiles
                
    Sabemos que no hay ningun peaton en el segundo conjunto 
        obtenemos falsos positivos
        como fruto de este proc obtenemos una cierta de ventanas que son incorrectas
            no contienen ningun peaton
            sucede porque nuestro modelo aprendido no es lo suf bueno
            consideramos las ventanas como dificiles
            realimentamos el sistema de aprendizaje con estas muestras negativas
  
![](https://k61.kn3.net/2/8/5/A/7/5/967.png)
  
    Realimentamos iterativamente    
        hasta q los falsos positivos q se obtengan sean muy pocos o ninguno
    
    El numero de positivos no cambia nunca , siempre es el mismo
    
APRENDIZAJE ACTIVO

![](https://k61.kn3.net/3/1/0/6/5/7/6E8.png)

    El bootstrapping se puede complemtar con el aprendizaje activo
    BUsca q la persona anote menos ejemplos positivos 
        pero q sean mas relevantes
        q esten mas cercanos a la frontera q este por separar muestras negativas de positivas
    
    Utilizamos un mecanismo similar al visto anteriormente
        pero en la fase de deteccion no solo introducimos las img negativas para obtener negativos dif 
        sino q tambien introducimos las img q tienen peatones
            para ver cuales de eoss peatones de tectar y cuales no
            
![](https://k61.kn3.net/9/A/8/7/7/A/704.png)
     
    ahora este resultado pasa a manos del anotador 
        esta persona en vez de anotar cualquier peaton al azar de la imagen
            anota los peatones q sabe ql modelo q tiene el sistema no es capaz de detectar
                de algunamanera estos son positivos dificiles para el sistema en ese momento

En cada iteracion se cumple con el bootstraping tantas veces como sea necesario
    para reducir el n de falsos positivos
    se los pasa a la persona y esta decide introducir nuevos positivos 

ESte video es uno de los tantos que vamos a dedicar para
    Como evaluar el rendimiento de los sistemas detectores de objetos q estamos diseñando 
    
### Evaluación de la clasificacion por ventana (I)

Ahora EVALUAREMOS EL RENDIMIENTO DEL CLASIFICADOR
    aplicado sobre un cjto de ventanas candidatas
    
![](https://k60.kn3.net/3/B/4/1/A/0/A5A.png)    
    
Si partimos del esquema genreal del curso
    el objetivo final es cuantificar como funciona nuestro detector
    hoy solo evaluaremos como funciona el clasificador
        nos centraremos en esta parte del esquema 

![](https://k61.kn3.net/6/8/D/7/1/5/33B.png)    

Supongamos que hemos definido un clasificador de personas
    Dado un conjunto de ventanas candidatas
        La respuesta del clasificador podrá ser
            Correcta    
            No Correcta
            
        Veremos como cuantificar estas respuestas
        
¿Como podemos evaluar el resultado de nuestro clasificador?

![](https://k61.kn3.net/D/A/C/1/E/A/F88.png)

    Supongamos un cjto de candidatos
    Supongo q vamos a representar el resultado de la sgte manera
        Representamos el resultado del clasificador como una circunferencia
            Todos aquellos objetos que queden dentro
                seran clasificados como positivos por nuestro clasificador
                los que queden fuera seran clasificados como negativos 
            
![](https://k61.kn3.net/4/B/7/F/6/6/837.png)

    Ej las ventanas en verdes fueron clasificadsa como personas
        las ventanas en rojo fueron clasificadas como no personas
        
        ¿es una buena clasificacion? antes de contestar esto necesitamos introducir
            el concepto de ground truth
            
GROUND TRUTH

![](https://k61.kn3.net/9/E/1/8/5/D/605.png)

    Es un termino que viene de teledeteccion
        se usa para referirse a la etiqueta q tiene cada punto del terreno en imagenes satelites
            indica el tipo de suelo que esta representando ese punto 
            
    El aprendizaje computacion se usa para referirse al resultado correcto q deberia dar un clasif  
    
    En neustro caso , el ground truth correspondera al cjto de ventans de las imagenes correctamente etiquetadas con el obj que contiene
    
MATRIZ DE CONFUSION

![](https://k61.kn3.net/9/E/1/8/5/D/605.png)

    Herramienta basica para visualizar el rendimiento del clasificador
    Suponemos la clase persona
        sera como tratar la existenica de la clase persona y la clase no-persona
            una matriz 2x2 q representara el comportamiento del clasific sobre estas 2 clases
            las filas representaran las instancias reales q vienen dadas por el ground truth
            las columnas representaran las predicciones de los clasificadores q tamos analizando
            En la primra columna tendremos las respuestas positivas del clasificador
                Las que ha clasificado como personas
                En la prirea fila de esta columna tendremos los reales positivos
                    representan lso candidatos correctamente clasificados como personas
                        en el dibujo corresponden al fondo verde
                        
                En la segunda fila tendremos los falsos positivos 
                    representan los candidatos q han sido incorrectamente clasifc como personas
                        en el dibujo corresponden al fondo naranja
                        
            En la segunda columna tendremos las respuestas negativas del clasificador 
                En la prirea fila de esta columna tendremos los falsos negativos
                    reṕresentan lso candidatos q son personas y q han sido incorrectam clasifc como no personas
                        en el dibujo corresponden al fondo violeta
                En la segunda fila de esta col tendremos los reales negativos
                    Estos representan lso candidatos q han sido correctamente clasi como no personas
                        Corresponden al fondo azul del grafico 
                        
![](https://k61.kn3.net/2/0/1/2/2/6/8B0.png)

Ejercicios de practica

![](https://k60.kn3.net/9/4/A/0/7/D/613.png)
![](https://k60.kn3.net/F/8/B/8/2/F/EB8.png)

Analisis de la matriz de confusion
    Se definen 2 medidas
    La exactitud  ( Accuracy )
    La precision  ( Precission)
    
Exactitud

![](https://k61.kn3.net/E/D/4/E/D/A/0D3.png)

    Mide la proximidad entre el resultado global del clasif y la clasif perfecta
        Se calcula cuantitativamente entre la suma de los reales positivos y reales neg 
            partido por el numero total de candidatos q han sido clasificado
                q corresponde al n total de elemen q estan dentro de la matriz de confusion
        Analiza la diagonal de la matriz de confusion ( Reales neg y reales positvos)
        
Precision

![](https://k60.kn3.net/E/4/7/7/B/C/19A.png)

    Mide la calidad de las respuestas positivas del clasificador
        se calcula cuantitavente entre el cociente de reales positivos 
            y la suma de todos positivos dados por el clasificador (tanto reales como falsos )
        Por lo tanto analiza la primrea columna de la matriz de confusion  
        
        
Ejercicios 

![](https://k60.kn3.net/6/F/A/A/5/F/268.png)
![](https://k61.kn3.net/1/4/0/1/1/6/33C.png)

### Evaluación de la clasificacion por ventana (II)

Volvemos a tocar el tema de como evaluar el rendimiento de un clasificador
    cuando se dedica a clasificar ventanas candidatas dentro de un detector
    partimos de q aprendimos a construir matrices de confusion
        con las medidas de exactitud y precision
    
Introduciremos 
    2 medidas mas : la sensibilidad y la especifidad
    como construir las curvas ROC
    
A partir de los resultados del clasificador construiremos la matriz de confusion
    definimos dos medidas generales sobre el clasificador
        dos medidas nuevas 
    la Curva ROC nos ayudara a decidir los mejores parametros para nuestro clasificador
    
![](https://k61.kn3.net/B/F/2/1/4/E/3B7.png)    

![](https://k61.kn3.net/2/2/A/7/9/9/73E.png])

Sensibilidad (Sensitivity o true positive rate)

    Mide la eficiencia en la clasifcacion de todos loe elementos q son de la clase
        Se calcula cuantitativamente en un cociente entre
            los reales positivos partidos entre la suma del total de instancias reales de la clase
        Osea q analiza la primera fila de la matriz de confusion

![](https://k60.kn3.net/A/E/D/6/4/3/068.png)

Especificidad (Specifity o 1-False positive rate)
    Mide la eficiencia en la clasifcacion de todos los elementos q no son de la clase
        Se calcula cuantitativamente en un cociente entre
            los reales negativos partidos por la suma del total de todas las instancias reales q tenemos en la otra clase
        Osea q analiza la segunda fila de la matriz de confusion 
   
![](https://k60.kn3.net/4/5/D/5/9/0/37A.png)

Resumen de la matriz de confusion

![](https://k61.kn3.net/2/5/E/4/5/B/AE8.png)

    La diagonal de la matriz de confusion se relaciona con la exactitud 
    La primra columna servia para el calculo de la precision
    La sensibilidad se calcula sobre la primera fila de la matriz de confusion
    La especifidad se calcula sobre la segunda fila de la matriz de confusion
 
Ejercicios

![](https://k60.kn3.net/7/B/9/2/B/B/BD2.png)
![](https://k61.kn3.net/0/C/2/4/D/F/C5C.png)
![](https://k61.kn3.net/A/1/5/C/B/6/E15.png)

¿Como podemos usar estas medidas para fijar los mejores parametros para nuestro clasif?

    Cualqueir clasif presenta siempre algun parametro q se relaciona con el umbral
        umbral que va a determinar la decision entre ser o no ser de la clase
        Si suponemos la frontera entre ser o no ser persona podemos imaginar una sit como la sgte
        
![](https://k61.kn3.net/B/0/6/7/2/2/9A1.png)
        
    La variacion de un parametro permite aprox la frontera de decision hacia la clase persona
        si aumentamos la especifidad y disminuimos la sensibilidad ( en este caso )
        
    En cambio si alejamos la frontera de la decision de la clase persona entonces
        disminuiremos la especifdad y aumentaremos la sensibilidad 

![](https://k61.kn3.net/E/B/8/C/2/F/016.png)

Cada umbral determinara un clasificador diferente
    La variacion de estos parametros nso determinara una familia de clasif
        cuyos resultados pueden ser estudiados globalmente 
     
Curvas ROC

![](https://k61.kn3.net/7/0/B/8/F/1/EE5.png)

A partir de estas medidas se puede construir una representacion q describe el comportam del clasif
    en funcion del umbral de discriminacion
    en el eje de las Y se representan la sensibilidad
    en el eje de las X se representan 1-Especifidad
    
    Para cada clasificador sepuede construir una curva q una los ptos representados dentro de este espacio para cada uno de los umbrales
    Los parametros ideales para un clasificador serian aquellos que se colocaran en los ptos
        (1,0) del espacio
            corresponden a un True positive rate =1 
                False positive rate =0 
                
Ejemplo

![](https://k61.kn3.net/3/C/E/6/2/C/274.png)
![](https://k61.kn3.net/B/8/F/F/E/4/8D4.png)

Uniendo todos los ptos de los clasifiacdores obtenemos la curva ROc

    el mejor clasific para esta familia
        se encontraria entre los umbrales del clasificador q va entre el clasific 4 y el clasif 5
        son aquellos q correspond a la menor distancia con el clasif ideal q estaria en (0,1)

### Evaluacion de renimiento del detector (I)


Vamos a estudiar la evaluacion del rendimiento de TODO el detector

![](https://k61.kn3.net/D/4/2/A/2/6/BE3.png)

    Antes solo habiamos evaluado el rendimiento del clasificador 
    Para aprender a evaluar el resultado final del detector:
        partiremos de q tenemos un cjto de img de evaluacion con su ground truth correspondiente
    Introduciremos una medida de solapamiento entre la ventana detectada y la coresp ventana del ground truth
        Con el umbral de solapam que definira en una primera instancia q son los reales positivos del resultado final
        
    Definiremos finalmente , la tasa de error , la tasa de detecc y la tasa de falsos pos
        por imagen
        
    Para la comparacion de detectores
        construiremos la curva de tasa de error vs falsos positivos por imagenes
        calculcaremos el area bajo esta curva como indicador global
        
![](https://k60.kn3.net/1/D/1/E/2/E/66E.png)

El resultado global de cualquier sistema detector 
    es una o varias ventanas dentro de la img dada
        nos referimos a esta ventana como ventana detectada Vdt 
    Para evaluar si este resultado es bueno 
        necesitamos el ground truth del cjto de img de evaluacion
    
    El ground truth de deteccion sera un cjto de ventanas para cada img del cjto de evaluacion
        Llamaremos a estas venanas Vgt     
    
    
Una ventana detectada sera correcta si su grado de solapamiento con una ventana del ground truth
    es suficiente
    
![](https://k60.kn3.net/0/6/5/8/4/E/C2D.png)    
    
    Dada dos ventanas con potencial de solapamiento
        Ventana Detectada ->  Vdt
        Ventana GroundTruth-> Vgt
        
        Representaremos en verde la ventana del ground truth
        En amarillo la ventana q ha retornado nuestro detector
        
        El calculo de solapamiento vendra dado por el cociente entre 
            el area de interseccion de las dos ventanas 
            partido en
            el area de la union de las dos ventanas 
        Para determinar si el solapam es suficiente ,loharemos con un umbral
            ES usual asumir un umbral de 0.5
            
![](https://k61.kn3.net/3/E/8/0/8/0/70D.png)      
      
El umbral de solapamiento entre las ventanas detec y las ventanas del ground truth 
    viene dado por el cociente entre la interseccion de las 2 ventana y la union de estas 
    El cociente es el parametro S
    
    Si observamos el comportamiento del parametro S vemos que
        es 0 para el caso q no existe solapamiento
        es 1 ara el caso de coincidencia perffecta
        es 0.5 cuando el solapamiento ocupa como min la mitad de la union entre las 2 ventanas
        
    El umbral que apliquemps sobre esta variable determinara los cjtos de
        reales positivos
        falsos positivos
     Entonces para cada umbral este cjto cambiara y determinara la poblacion posterior 
     
Diferente tipo de falsos positivos que puede devolver un detector

![](https://k61.kn3.net/3/C/F/8/7/5/A52.png)

    Los mas claros son aquellos en los q no hay solapamiento con el ground truth
    EN los que existe solapamiento pero no suficiente   
        Incluye casos de detecc mucho mas pequeñas q la ventana del ground truth
    Multiple detecciones sobre una misma ventana del ground truth
        Una de ellas puede ser considera como real positivo 
        El resto como faslso positivos (penalizando el comport global del detector)
        
Medidas que cuantifiquen las detecciones

![](https://k61.kn3.net/A/7/4/C/A/3/156.png)

    Tasa de deteccion: 
        La razon entre el num de buenas detecciones y el num total de objtos total del ground truth
        Se calcula globalmente sobre las ventanas 
        
    Tasa de error
        Se calcula como 1 - la tasa de deteccion
        
    Tasa de faslsos positivos por imagen
        La razon entre el num total de falsos positivos detectado en todo el cjto de eval partido
            sobre el num total de img que tenemos ene l cjto de evaluacion o ground truth
            
    Todas estas medidas se calculan a partir de un umbral de solap fijado a priori
    
Comparacion del rendimiento de distintos detectores

![](https://k60.kn3.net/0/1/D/4/A/4/6DC.png)

    La comparacion habitual es la q representa la tasa de error vs la tasa de falsos pos por img
    Esta grafica introduce el efecto de los paramteros del clasiifacdor
        al igual q las curvas ROC
        
    para cada posible umbral del clasificador introducimos el pto correspo a la tasa de error y falsos positivos
        siempre para un mismo umbral fijado a priori igual para todos los clasificadores 
        
    Entonces se construye una curva decreciente 
        a medida que vamos variando el umbral de clasifc la tasa de error varia inversamente a la tasa de flasos positivos por imagen 
        
        Una buena medida del rendimiento global del clasificador es
            calcular area bajo la curva 
            valores bajos = buen comportamiento del clasificador
            
Comparacion de deteccion por imagen y comparacion por ventana ( video anteiror )