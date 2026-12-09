# Resistencias fijas #
Algunas aplicaciones de uso
Las resistencias fijas tienen muchas aplicaciones en el mundo de la electrónica. Se pueden encontrar en aparatos que utilizamos habitualmente, como ordenadores, televisores, radios, cargadores y otros electrodomésticos. Su función principal es controlar el paso de la corriente eléctrica. También se utilizan en las luces LED para regular la corriente, en las fuentes de alimentación para ajustar el voltaje y para evitar posibles daños en otros componentes electrónicos.

Variedades
Las resistencias fijas se pueden clasificar en varios tipos según el material y la forma en la que están fabricadas. Las de carbón son de las más sencillas y tienen un precio económico. Las de película metálica destacan por su precisión y por mantener un funcionamiento estable. Las bobinadas están formadas por un hilo metálico enrollado y se utilizan cuando es necesario soportar una mayor potencia. Por último, las resistencias SMD se caracterizan por su pequeño tamaño y porque se colocan directamente sobre las placas de los circuitos electrónicos.

Imagen real:

<img width="470" height="340" alt="image" src="https://github.com/user-attachments/assets/128c1730-affd-40df-bd2a-734d9cbdf5ed" />

# Resistencias variables #

¿Para qué sirve?
Las resistencias variables son componentes electrónicos que permiten cambiar el valor de la resistencia de un circuito. Gracias a ellas, se pueden controlar diferentes funciones, como el volumen de un aparato, la intensidad de la luz o la velocidad de algunos motores eléctricos.

Funcionamiento interno
En su interior tienen un material que ofrece resistencia al paso de la corriente y una pieza móvil llamada cursor. Al mover esta pieza, cambia la cantidad de material resistivo por la que pasa la corriente, haciendo que la resistencia aumente o disminuya. De esta manera, se puede controlar el funcionamiento de diferentes partes de un circuito electrónico.

Algunas aplicaciones de uso
Las resistencias variables se encuentran en muchos aparatos electrónicos, como radios, televisores, altavoces y lámparas regulables. Se utilizan principalmente para ajustar el volumen, cambiar el brillo de las luces o controlar la velocidad de algunos motores. También sirven para modificar señales eléctricas y realizar ajustes en distintos circuitos.

Variedades
Existen varios tipos de resistencias variables. Los potenciómetros permiten cambiar la resistencia manualmente mediante una rueda, un botón o un deslizador, y se utilizan, por ejemplo, para regular el volumen.

Las NTC son resistencias que disminuyen su valor cuando aumenta la temperatura, por lo que se utilizan en sensores térmicos. Las PTC funcionan al contrario, ya que su resistencia aumenta cuando sube la temperatura y se emplean en sistemas de protección.

Por último, las LDR son resistencias que reaccionan a la cantidad de luz que reciben. Cuando hay mucha iluminación, su resistencia disminuye, mientras que en la oscuridad aumenta. Se utilizan en farolas automáticas, alarmas y sistemas que encienden o apagan luces dependiendo de la iluminación.

# Condensadores #
¿Para qué sirve?
Los condensadores son componentes electrónicos que permiten almacenar energía eléctrica durante un tiempo y devolverla al circuito cuando es necesario. También ayudan a mantener estable el voltaje, filtrar señales eléctricas y reducir las variaciones de tensión que pueden afectar al funcionamiento de los circuitos.

Funcionamiento interno
Un condensador está formado por dos placas metálicas separadas por un material aislante llamado dieléctrico. Cuando se conecta a una fuente de alimentación, cada placa acumula cargas eléctricas opuestas, generando un campo eléctrico entre ellas. Así consigue almacenar energía y liberarla cuando el circuito lo necesita. La capacidad de almacenamiento de un condensador se mide en faradios (F).

Pruebas
1,46” 1,51” 1,56” 1,62” 1,60” 1,53”

Media: 1,55"

Algunas aplicaciones de uso
Los condensadores están presentes en muchos aparatos electrónicos, como ordenadores, televisores, radios, cargadores y electrodomésticos. Se utilizan en las fuentes de alimentación para reducir las variaciones de voltaje, en los equipos de sonido para filtrar señales eléctricas y en algunos motores para ayudar a que arranquen y funcionen correctamente.

Variedades
Hay distintos tipos de condensadores dependiendo de los materiales con los que están fabricados. Los cerámicos son pequeños y se utilizan principalmente para eliminar interferencias y filtrar señales. Los electrolíticos pueden almacenar bastante energía y suelen encontrarse en fuentes de alimentación. Los de película están fabricados con materiales plásticos y destacan por su estabilidad. Por último, los de tantalio tienen un tamaño reducido y pueden ofrecer una capacidad de almacenamiento bastante alta.




## Cálculo y comprobación del valor de una resistencia

Durante la práctica, el profesor nos proporcionó una resistencia y tuvimos que calcular su valor utilizando el **código de colores de las resistencias**. Después de calcular su valor, utilizamos un **potenciómetro** para comprobar si el resultado era correcto.

Primero observamos las bandas de colores que tenía la resistencia. Los colores eran:

- **Marrón**
- **Rojo**
- **Marrón**

Para calcular el valor de la resistencia seguimos el código de colores:

- El primer color, **marrón**, representa el número **1**.
- El segundo color, **rojo**, representa el número **2**.
- El tercer color, **marrón**, indica el multiplicador, que en este caso es **×10**.

Después juntamos los dos primeros números y multiplicamos por el valor del multiplicador:

**12 × 10 = 120 Ω**

Por lo tanto, el valor teórico de la resistencia era de **120 ohmios**.

Después de calcular el valor, utilizamos un potenciómetro para comprobarlo. Para ello tuvimos que ajustar el potenciómetro hasta conseguir que su resistencia fuese igual a la resistencia que nos había dado el profesor. Fuimos girando poco a poco el mando del potenciómetro hasta que el valor medido se acercó a **120 Ω**.

Al ajustar el potenciómetro, el valor que tuvimos que darle fue aproximadamente de **120 ohmios**, comprobando así que el cálculo realizado con el código de colores era correcto.

Esta práctica nos sirvió para aprender a leer el valor de una resistencia mediante sus colores y a comprobar de forma práctica su valor utilizando un componente regulable como el potenciómetro.

# Circuito de inversión de giro de un motor con LDR

En esta práctica he realizado en Tinkercad un circuito basándome en un esquema que nos dio el profesor en clase. El objetivo del circuito es conseguir que un motor cambie de sentido de giro dependiendo de la cantidad de luz que recibe una fotorresistencia (LDR).

El circuito está formado por una batería, un motor de corriente continua, un relé, un transistor, una LDR, varias resistencias y un diodo de protección.

La **LDR** es un sensor que cambia su resistencia según la luz que recibe. Cuando hay más luz su resistencia baja y cuando hay menos luz aumenta. Este cambio hace que varíe la corriente que llega al transistor.

El **transistor** funciona como un interruptor electrónico. Cuando recibe suficiente corriente desde la LDR, se activa y deja pasar corriente hacia la bobina del relé.

El **relé** es el componente que hace que el motor cambie de sentido. Cuando el relé cambia de posición, invierte la polaridad que llega al motor. Como los motores de corriente continua cambian de dirección al cambiar la polaridad de sus conexiones, el motor empieza a girar en el sentido contrario.

El **diodo** sirve para proteger el transistor de los picos de tensión que puede producir la bobina del relé cuando se activa o se desactiva.

El funcionamiento del circuito es el siguiente:

- Cuando la cantidad de luz cambia, la LDR modifica su resistencia.
- Esto cambia la señal que recibe el transistor.
- El transistor activa o desactiva el relé.
- El relé cambia las conexiones del motor.
- Al cambiar la polaridad, el motor cambia su sentido de giro.

Gracias a este circuito se consigue controlar automáticamente la dirección de un motor utilizando un sensor de luz. Este tipo de sistema se puede usar en mecanismos que necesitan moverse según la iluminación, como seguidores solares o sistemas automáticos.

# Resultados #

Dibujo orientativo: 

<img width="391" height="220" alt="image" src="https://github.com/user-attachments/assets/02ecc532-4169-45e0-a366-27928166d82c" />



Resultado en tinkercad:


<img width="1208" height="825" alt="image" src="https://github.com/user-attachments/assets/19d5d00b-78ad-4f52-8d7b-6fb85424b0f7" />

