
***
###  **Week 1: Formación de la imagen** 

* Todo sistema detector de objetos tiene siempre una entrada y una salida.

    La entrada será: 

        una imagen
        un indicador del objeto que queremos detectar
    La salida será

        La ventana o conjunto de ventanas con el objeto indicado 
        
* Una imagen consta de una matriz de pixeles

    Un pixel representa la menor unidad homogenea dentro de la Imagen

    Una imagen color esta formada por 3 canales R,G,y B 

        Cada pixel viene dado por 3 valores numericos en un rango de 0 a 255 
            0 indica la ausencia de un color
            255 indica la maxima intensidad de color en ese punto
    En muchos problemas se trabajara con la intensidad,se puede estimar como la suma de los 3 canales

        (R+G+B)*255/(max(Ri+Gi+Bi)) ecuacion normalizada en un rango de 0 a 255
        La mayor intensidad correspondera al blanco y la menor al negro
        
* El color de un pixel depende:

    1.El color de la luz que ilumina la escena


        El color depende de la longitud de onda
             Espectro visible de 400nm a 700nm de violeta a roja
        En la practica puede tener varias componentes de longitud de onda
        
    2.El tipo de materia sobre la superficie que estamos capturando ese pixel


        Determina cuantas long de ondas son reflejadas y cuantas son absorbidas x la superficie
        La luz reflejada es un porcentaje de la luz incidente y se representa como una funcion de la long de onda denominada S
        La luz incidente tambien se puede representar como una funcion de la long de onda,denominada I
        La luz que finalmente llegará a la camara sera un producto de ambas funciones
            Tiene en cuenta las long de ondas de cada componente     
        
    3.La sensibiidad de la cámara


        Tienen 3 sensores que son sensibles a la luz de ciertas long de onda 
        La sensibilidad de cada sensor viene dada x una funcion R,G,B 
        Intentan cubrir la sensibilidad en todo el espectro visible con estos 3 sensores
        El result final de RGB de cada pixel será 
           (R,G,B)=(Integral(I(λ)S(λ)R(λ)dλ), Integral(I(λ)S(λ)G(λ)dλ), Integral(I(λ)S(λ)B(λ)dλ) )

* ¿Por que 3 canales?


    La camara tiene 3 sensores MOS con sus filtros
    Inspirado en el sistema visual humano

        En el ojo hay 3 células sensibles al color: los conos


            Células fotoreceptoras en la rétina, hay 3 tipos:
                L: Long
                M: Medium
                S: Short 
                Cada una de ellas identifica una parte del espectro visible
                Se distribuyen de forma no uniforme en la retina , hay mas celulas LyM que S
                Relacion: L   : M    : S
                          11.2: 5,33 :1

* En la deteccion de objetos a veces se utilizan otros tipos de imagenes

    Infrarrojos


        Imagenes RGB-NIR ( Near Infrarred )
            Añaden un canal no visible q contiene la sensibilidad a la luz infrarroja cercana
                700nm a 1100nm
                La apariencia de estas img son indptes del color 
                Pueden aportar informacion a la hora de definir los descriptores de los objetos
                
        Imágenes Térmicas


            Capturan la emision infrarroja de todos los objetos (relacionada con la temperatura )
                Rango de 8 um a 15 um
                Muy utilizada para la deteccion de objetos en la oscuridad
                Sensores especificos , asignan un blanco a zonas de alta temp y negro a las de baja
    
    Profundidad (RGBD ,D=Depth);


        Imagenes capturadas por un dispositivo que añaden un canal 
            Donde se repr una estimacion de la profundidad del obj respecto a la camara



###  **Week 1: Caracteristicas del pixel** 


Se parte del descriptor mas simple , q utiliza caracteristicas del pixel


    En este caso de las caracteristicas de color
    Se utiliza un clasificador de deteccion de manos
    Nos centraremos en el modlo de extraccion de caracteristicas y en la clasific de candidatos
    
La decision del descriptor a utilizar es una idea clave    


    El descriptor esta ligado al modulo de extraccion de caracteristicas
    
Dada una imagen de entrada el objetivo es detectar los objetos(manos)


    Para hacerlo se utilizara el color de la piel
    Suponemos q una mano es una region conectada de pixeles del color de 'piel'

Nos queda un modelo simplificado de 3 fases 


    Imagen ->( [ExtraccionDeCaracterisitcas] ->[Clasific de Candidatos] ->[Generacion de Ventanas] )    
        En el modulo extractor de caracteristicas 
             Tomaremos el valor RGB De cada pixel como descriptor
        En el modulo clasificador de candidatos
            Se estableceran los limites de cada caracteristica de color para determinar los margenes de la clase piel
        En el modulo generador de ventana se extraeran las regiones conectadas de pixeles de clase piel y se extraeran los objetos detectados
        
Dada una imagen de entrada    

    
    Se extraen las caracteristicas de cada pixel (descriptor)
    Se forma el espacio de color del descriptor (3D) con ejes R G B
        Dentro de este espacio se pueden identificar los objetos en funcion a su cercania a los ejes
            Una nube correspondera a la ropa,otra a la piel y otra al fondo
                a partir de aca se puede adaptar el paso de la clasificacion definiendo los limites y el centro de cada objeto 

¿Que pasa si se producen cambios de intensidad? (la luz es mas tenue)


    Su representacion en el espacio de color sera diferente
        Los colores ahora aparecen mas agrupados
        El clasificador usado previamente en la imagen original, estara desfasado
        puntos depiel quedaran fuera y captara puntos que no son de piel
            El clasificador deja de funcionar en imagenes con cambio de intensidad
            
Solucion: Pasar al espacio de coordenadas cromaticas


    Elimina los efectos de la intensidad de la imagen (produce invarianza)
    Las coordenadas cromaticas se calculan dividiendo por la intensidad
        (R G B) = ((R/(R+G+B)) (G/(R+G+B)) (B/(R+G+B)))
    Este descriptor es complemtamente invariante a la intensidad
        Es de dimension 2D , es una proyeccion sobre un plano R+G+B=1

¿Que pasa si la imagen presenta cambios de color,por cambio de luz o cámara?


    La posicion de los pixeles de color variaria para cada imagen en el espacio 
    El clasificador inicial con sus mismos parametros captara puntos q no son color piel 
        Los resultados del clasificador deja de funcionar
        Sera dificil adoptar un clasificador que funcione para TODAS las imagenes distintas

Solucion: Procesamiento previo a TODAS las imagenes


    Convertir la imagen a una imagen canonica
        Imagen como si fuera adquirida por una luz controlada
    Algoritmo White Patch
        Intenta eliminar el efecto global del color en una imagen 
        Asume q los valores max de RGB q aparecen en esa imagen corresponden al color de una superficie blanca y por tanto al color de luz de esa escena q se proyecta en esa superficie blanca
        Para estimar el color de la luz se calcula el valor maximo de cada canal Rmax(I),Gmax(I).Bmax(I)
        Suponemos q el color de la luz blanca es (255,255,255)
        Para eliminar la luz blanca se divide
        (R G B)=((255/(Rmax(I))*R) (255/(Gmax(I))*G) (255/(Bmax(I))*B))

###  **Week 1: Componentes conexas**

El resultado de una clasificación sobre descriptores de pixeles nos daba una imagen binaria donde se distinguia el fondo del objeto 


    Tomaremos esa imagen binaria y agruparemos los pixeles de tal manera q podamos pasar de pixeles a regiones (componentes conexas)
    La extraccion de componentes conexas esta relacionada con la localizacion de los obj dentro de la imagen
    Esta clase se centra en el modulo de Generacion de candidatos
        Este modulo puede estar antes o despues del modulo de extraccion de caracteristicas
        Siempre estara antes de la clasificacion
        Para este ejemplo se usara el modulo simplficado de 3 modulos , por lo que correspondera a la generacion de ventanas
        
Dada una imagen de entrada(manos)


    Se aplica un clasificador sobre el descriptor de color
        Los pixeles en blanco representan pixeles de color piel
        LOs pixeles en negro representan los q no han sido reprsentados como piel
    A partir de estos resultados nos planteamos la generacion de ventanas en dos pasos
        1.Etiquetaje de regiones conectadas o conexas de la imagen (labelling)
        2.Localizacion de ventanas (calcular la ventana q la contiene)
        
Labelling:


    Para la extraccion de componentes conexas se aplica el algoritmo de equitaje
        Dar una misma etiqueta a una misma region conexa que aparece en la imagen
            Hacer 2 recorridos sobre la imagen pixel a pixel 
                De izquierda a derecha
                De arriba a abajo
        Suponemos que los pixeles q forman parte de la region valen 1
        Los que no forman parte de la region(fondo) estan en 0
        
    Paso 1: En el primer recorrido se asigna una etiqueta a cada pixel que este a 1
        El valor de la etiqueta dependera de sus vecinos superior e izquierdo segun conectividad
            Guardará posibles equivalencias
            
    Paso 2: En el segundo recorrido se resolvera  todas las equivalencias q se han encontrado y se volveran a equitear los pixeles que lo requieran
    
    En las imagenes digitales hay 2 tipos de conectividad
        4-Conectividad: Considera como vecinos conexos del pixel a los que estan en dir horizontal y vertical
        8-Conectividad: Considera ademas como conectados, los q estan en la diagonal
    Segun q tipo de conectividad usemos, el algoritmo debera dar resultados diferentes
    
    En el paso 1 nos podemos encontrar con 3 situaciones diferentes
    Caso1: SI (Vecinos=0) entonces ASIGNAR ETIQUETA NUEVA
        Se debera mantenre un contador de etiquetas que ira creciendo a medida q encontremos + regiomnes
        
    Caso2: SI (vecino<>0) entonces ASIGNAR LA ETIQUETA DEL VECINO   
        Si el pixel actual tiene un vecino distinto a 0 , pero SOLO UNO
        Estamos encontrando un nuevo pixel de una region que ya conociamos
    
    Caso3: SI (Mas de un vecino <>0) entonces ASIGNAR UNA ETIQUETA DEL VECINO e INDICAR EQUIVALENCIA
        Cuando el pixel actual tiene mas de 1 vecino con un pixel a 1
            Podriamos asignarle hasta 2 etiquetas(segun el ejemplo) siguiendo un criterio prestablec
                Ej la etiqueta mas inferior a la izquireda
            Se guardara la equivalencia q acabamos de encontrar
                La region etiquetada como E1 y la region etiq E2 pasaran a ser la misma region
                Guardar=E1+E2
    
    En el paso 2  se resolveran todas las equivalencias q encontramos y se volveran a etiquetar los pixeles q lo requerian segun las equivalencias
    Se deberian reducir el numero de regiones totales 
    
Localizacion de ventanas:


    Se calcula la localizacion de cada region
    Para cada etiqueta se busacara los extremos superior izquierdo y inferior derecho como localizadores de la ventana del objeto 
        EStos se encuentran maximizando/minimazndo los valores de las coordenadas de los pixeles dentro de la imagen

###  **Week 1: Template Matching**   


Se introduce un metodo basico para la deteccion de objetos
    Template Matching
    Definido para la deteccion, puede funcionar muy bien en ambientes controlados
    
Recordando el descriptor de pixeles basado en color que vimos anteriormente
    Desventajas: Basado en la informacion del pixel,es MUY sensible a cambios y sobre todo no consideran la informacion espacial , no tiene en cuenta la forma del objeto

Template Matching


    Se basa en el uso de un descriptor que introduce la forma del objeto de manera total
    Es decir que pasamos del descriptor Simple basado en el color de pixel a 
        Un descriptor total que considera la imagen entera del objeto (mano)
    
    Es un metodo para detectar una ventana dentro de una imagen
        Aquella ventana que se asemeja mas al template patron que estamos buscando
        Suponemos que el template define el objeto que queremos detectar
        Patron=template
        
Algoritmo Template Matching tiene 2 pasos escenciales

    
    1.Calculo de la diferencia
        Se calcula para cada punto de la imagen, la diferencia entre el patron y la ventana de la imagen que rodea ese punto.
        El resultado es un mapa de las diferencias,entre el objeto y cada ventana de la imagen
    
    2.Extraccion de minimos
        Se localizan las ventanas (dependiendo de la aplicacion, si queremos detectar una o varias manos) y estudiaremos extrayendo los mínimos locales del mapa de diferencia q hemos calculado en el punto anterior.
        
En el esquema general de un sistema detector de objetos nos concentraremos en


    Modulo generador de candidatos ( deslizamiento por toda la imagen)
    Clasificacion de candidatos (clasificacion segun la dife con la imagen)
    
En el esquema simplificado de 3 pasos


    En la generacion de candidatos:
        Se deslizara la imagen del template sobre cada pixel de la imagen
    En la clasificacion de candidatos:
        Aplicaremos los 2 pasos q mencionamos antes
            Se calculara la dif entre el template y la ventana q se va deslizando x toda la imagen
            Para cada punto se calculara la dif entre las 2 ventanas
                Se guardara el valor en el pixel central de la ventana
                El resultado sera un mapa de diferencias
        Seguidamente se extraera el punto de minima diferencia del mapa obtenido, el max global del mapa,este punto indicara donde se encuentra la ventana q mas se parece a la mano  

Si queremos detectar todas las aparicienes de las manos aunque no coincidan con la mano del template
    Entonces calcularemos otros min locales del mapa de diferencias y en funcion del valor de su diferencia se puede determinar si la similitud es suf o no para poder decir q aquello es una mano
    en el ej corresponderia a las zonas mas oscuras del mapa de diferencias
    
Nos centraremos en el modulo de calculo de diferencias


    OBjetivo: Estimar un mapa de semejanza entre el template y la ventana correspondiente a cada pixel de la imagen
    Hay 2 maneras de estimar esta semejanza
    1.Calculando la diferencia entre el template y la imagen (DISIMILITUD)
    2.EStiamar un calculo de similitudes ( SIMILITUD )
    
1.Calculo de la diferencias


    Para poder expresar el calculo de la dif entre el template de la imagen expresaremos el template
        T(x,y): Template de tamaño s1xs2
        I(x,y): Imagen
    La diferencia en cada punto (x,y) se representa como la dif entre todos los puntos alineados del tempalte y de la imagen, para representar el desplazamiento de todos los puntos de la ventana se utilizaran las variables x' y y' q tomaran todos sus valores en funcion del tamaño de la ventana
    
![](https://k61.kn3.net/1F210AC3F.png)
    
    Ejemplo 
    
![](https://k61.kn3.net/4BBD9707B.png)
    
    Los valores se encuentran normalizados como resultado en la imagen sup derecha

    Otro ejemplo
    
![](https://k60.kn3.net/4CF0CB89A.png) 
   
¿Que pasa si el template presenta variaciones con respecto de la imagen?

![](https://k61.kn3.net/C5D8A9886.png)
    
    Al poner una mano de otra imagen, vemos q no existe ningun minimo predominante y q las regioens de minimos lcoales son amplias y deslocalizadas
    
¿Como se comporta el template matching cuando hay cambios de intensidad?

![](https://k61.kn3.net/9EA303285.png)
    
    Se concluye que en el caso de cambios de intensidad , no se cuenta con la propiedad de la invarianza al cambio de intensidad
    
2. Calculo de similitud 

   
    Dentro del modulo de Clasificacion de candidatos cambiamos el nombre a los submodulos
        Calculo de la similitud -> Decision sobre la similitud 
        Iugal q antes se denota el template T y la imagen I
        La similitud se calculara como el producto de todos los puntos alineados del template y la imagen
        El producto de una region x una ventana es un buen detector de similitudes
        Ademas se añade un denominados q normaliza por la energia propia de cada ventana
            Para tratar de conseguir invarianza con la intensidad 
            
![](https://k60.kn3.net/672A2924A.png)
            
        Ejemplo
        
![](https://k61.kn3.net/DD798BBC0.png)
              
    Ejemplo con imagenes con variaciones de intensidad
    
![](https://k60.kn3.net/695DD19CE.png)
        
        COncluimos q el template matching con similitud basada en correlacion normalizada presenta la prop de detectar objetos con invarianza al cambio de intensidad

###  **Week 1: Caracteristicas locales** 

Se introducen descriptores de objetos
    Descriptores basados en caracteristicas locales
    INformacion de pixel= informacion de su vecindad 

Hasta ahora vimos descriptores


    Basados en caracteristicas del pixel 
    Basados en toda la imagen (template matching)
    Basado en caracteristicas locales <- ahora
    
Caracteristica local (Local Feature)


    Es una propiedad que describe las propiedades de un pixel de la imagen con relacion a su vecindad
    Pueden presentar formas especificas como estructuras propias ( ser un punto o contorno )
 
Una manera generica de detectar caracteristicas locales es usando la convolucion con una forma local


    La forma local se llama filtro o Kernel 
    Es una operacion matematica entre dos funciones f y g
    Intenta representar el grado de solapamiento entre 2 funciones
    
![](https://k61.kn3.net/3/B/9/7/7/A/EFF.png)
    
    Se intenta cuantificar el grado de solapamiento entre un punto de la imagen q corresponde a f y un kernel o patron que corresponde a la G
    La imagen se la denota con I y el kernel con la letra K
    
![](https://k60.kn3.net/9/C/B/4/2/0/F5B.png)
    
Ejemplo

![](https://k60.kn3.net/A/E/6/6/A/E/DE7.png)
    
    Para referirnos al desplazamiento dentro del kernel 3x3 introducimso x' y' con referencia al centro del kernel (0.0)
    El producto central se corresponde con el centro del kernel y de la imagen pero en los demas componentes se ve que hay un intercambio entre la posicion imagen y kernel ( vease lso colores)
    
![](https://k61.kn3.net/2/F/8/9/0/6/EF0.png)
    
    La convolucion es una correlacion con el filtro invertido,salvo que se tenga un filtro simetrico
![](https://k61.kn3.net/9/E/F/9/2/3/F60.png)
    
Ejemplo  

![](https://k60.kn3.net/A/4/2/B/5/E/152.png)
    
    Un filtro interesante puede ser el que pasa de 1 a -1 o viceversa por 0
    
Descriptor sencillo q usa las caract locales q se extraen con la correlacion

    Ejemplo   
 
![](https://k60.kn3.net/4/6/C/8/5/5/C21.png)    

    Dadas todas las respuestas q son los resultados de convolucionar la imagen con los filtros indicados en cada una de ellas, definimos el descriptor asociado al pixel P de la siguiente manera
    Se crea un vector de caracterisitcas de 9 dimensiones puesto q se baso en 9 filtros diferentes
    cada dimension representara el rsultado de la convolucion entre un filtro de un determinado tamaño y una determinada orientacion de la imagen
    
![](https://k61.kn3.net/4/3/0/4/7/A/A25.png)
    
Ejemplo similar al del color de la mano, ahora con la textura de la mano


![](https://k60.kn3.net/8/A/2/D/2/3/3C5.png)
![](https://k60.kn3.net/8/D/C/2/0/5/564.png) 
![](https://k60.kn3.net/E/A/E/D/7/4/044.png)
![](https://k61.kn3.net/5/A/0/6/0/2/132.png)
