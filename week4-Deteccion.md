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
            