**DOCUMENTACIÓN**
===
## _Introducción_
#### Este proyecto consiste en una aplicación prueba de concepto que permite comprobar las capacidades de un nuevo producto en una organización. La prueba tiene como propósito, evaluar el desempeño en escenarios en los cuales, la cantidad de elementos en pantalla es mayor, ya que no se sabe si esto puede tener un efecto significativo sobre el desempeño en comparación a otros computadores similares.
#### El proyecto se desarrolla en Python, a través del módulo Pygame. Siendo el nombre de este “Mario Invasion”, basado en la temática clásica de Super Mario Bros de Nintendo. Comienza desde la pantalla de menú, en la cual, una vez que se abre, se aprecia la temática del juego en esta, en la que se presenta en fondo de pantalla clásico de Mario Bros, los tres enemigos magos que se van a presentar en cada nivel y a Mario (personaje por controlar con el cual se juega). Asimismo, se presenta el espacio en el que se introduce el nombre para poder jugar en uno de los 3 niveles por el cual se quiere empezar. De la misma manera, se presenta el apartado de la información del juego, instrucciones y una sección de los mejores 7 jugadores con los mejores puntajes.
#### Una vez iniciado el nivel escogido, se observa en la pantalla de este, el nombre del jugador, el puntaje por segundo, el nivel en el que se encuentra, el tiempo transcurrido desde que empieza el nivel, las vidas de Mario, los enemigos esparcidos y en movimiento por toda la pantalla (los cuales se tienen que esquivar y aumentan conforme se avanza de nivel), el personaje Mario (con el cual se juega y se esquivan los enemigos) y el botón para volver a la pantalla principal.
#### Respecto a los niveles, cada uno tiene una duración de un minuto y 3 vidas al comenzar, por lo que, si antes de que se cumpla en minuto, se pierden las vidas, se da el juego por perdido, caso contrario, se avanza al nivel siguiente. En caso de ganar el nivel 3, aparecerá una pantalla de gane con el nombre guardado y puntaje obtenido con un botón para volver a la pantalla de menú, caso contrario, aparecerá una pantalla de pérdida con el mismo nombre y puntaje obtenido y el mismo botón para volver a la pantalla de menú. En consideración al puntaje, se obtiene un punto por segundo en el primer nivel, 3 puntos por segundo en el segundo nivel y 5 puntos por segundo en el último nivel.
#### Mientras transcurre el tiempo, se puede jugar en el nivel que se está o en cualquier momento devolverse al menú principal, sabiendo que el juego no se le guardará si se sale de este sin haberlo terminado. Por lo que, al terminar el juego hasta el nivel 3, se guardará la cantidad de puntos que el jugador obtuvo hasta el final del juego y podrá observar si quedó entre los 7 mejores jugadores en la pantalla de mejores puntajes.
## _Secciones de código importantes_
### **Movimiento**
* Mario: Comienza al captar si se presionan las teclas, ya que con ellas se va a determinar hacia dónde se quiere mover a Mario entre los ejes “X” y “Y”. El movimiento se determina por la cantidad de pixeles desde la variable “player_vel”, por ejemplo, si el jugador quiere mover a Mario hacia la izquierda, será con la tecla “LEFT” pero se detendrá cuando este llegue a la coordenada 0, que es el inicio de la pantalla de juego y si presiona la tecla “RIGHT”, este se moverá hacia la derecha pero se detendrá en la coordenada 950 (debido al tamaño en pixeles de Mario y el ancho de la pantalla). Asimismo, si se presiona la tecla “DOWN”, Mario se desplaza hacia abajo hasta la coordenada 550 (parte inferior de la pantalla menos el tamaño en pixeles de Mario y el “piso” del escenario) y por último, la tecla “UP” hará que Mario se desplace hacia arriba y se detendrá cuando este llegue a la coordenada 0 (inicio de la altura de la pantalla). 

        keys = pygame.key.get_pressed()
        if keys[pygame.K_LEFT]:
            mariogame.left = True
            if mariogame.x <= 0:
                pass
            else:
                mariogame.x -= player_vel 
        if keys[pygame.K_RIGHT]:
            mariogame.left = False
            if mariogame.x + 50 + player_vel >= 1000 - 50:
                pass
            else:
                mariogame.x += player_vel
        if keys[pygame.K_DOWN]:
            if mariogame.y + 50 + player_vel >= 650 - 100:
                pass
            else:
                mariogame.y += player_vel
        if keys[pygame.K_UP]:
            if mariogame.y <= 0:
                pass
            else:
                mariogame.y -= player_vel

* Enemigos: Comienza desde la cantidad de enemigos definidos por una lista, ya que con esta se va a determinar hacia dónde se moverán aleatoriamente la cantidad de enemigos entre los ejes “X” y “Y”. El movimiento se determina por sus velocidades tanto en el eje “X” como en el eje “Y”, que cambia aleatoriamente también, cada vez que el enemigo rebota contra alguno de los 4 lados de la pantalla, ocurriendo cada vez que se genera un valor aleatorio para invertir el valor del eje por el cual rebota para dirigirse a cualquier otro lugar de la pantalla al cual rebotar y repetir el mismo procedimiento.

        def moveenemy(self):
            if self.x <=0:
                self.xspeed = random.randint(1,5)
                self.yspeed = random.randint(-5,5)
                hits.play()
            if self.x + self.xspeed + 50 >= 1000:
                self.xspeed = random.randint(1,5)*-1
                self.yspeed = random.randint(-5,5)
                hits.play()
            if self.y <=0:
                self.yspeed = random.randint(1,5)
                self.xspeed = random.randint(-5,5)
                hits.play()
            if self.y + self.yspeed +50 >= 550:
                self.yspeed = random.randint(1,5)*-1
                self.xspeed = random.randint(-5,5)
                hits.play()
            else:
                self.x += self.xspeed
                self.y += self.yspeed

## _Resultados_
#### Para que el juego tuviera un tamaño adecuado de acuerdo con su temática en las pantallas, se le asignó de largo 1000 pixeles de ancho por 650 pixeles de alto, cada una con su respectivo tema musical.

### **Pantalla de menú**
#### La pantalla de menú (Figura 1) contiene el fondo de Mario Bros clásico y se observan los botones de los 3 niveles a los cuales el jugador puede ingresar, el nombre del juego, los tres personajes enemigos (magos) y dos personajes de Mario para que el jugador conozca la temática, una indicación en la cual se le dice al jugador que ingrese su nombre y en dónde hacerlo y, por último, los botones de las pantallas de instrucciones, información y mejores puntajes.
#### Figura 1. Pantalla de menú del juego Mario Invasion.
<img width="751" alt="Figura 1  Pantalla de menú del juego Mario Invasion" src="https://user-images.githubusercontent.com/85317643/123034816-7e7c3300-d3a7-11eb-8369-bc2f00901706.png">

### **Pantallas de cada nivel**
#### En las pantallas de cada nivel (Figura 2, Figura 3 y Figura 4), el jugador observa un fondo clásico de Mario Bros (diferentes para cada uno), el botón “back” para volver a la pantalla principal, los enemigos (magos que Mario tiene que esquivar) moviéndose y rebotando aleatoriamente en toda la pantalla (aumenta la cantidad de estos conforme se avanza de nivel) y Mario (controlado por el jugador con las teclas de subir, bajar, izquierda, derecha), y por último, las etiquetas de: nombre de jugador, puntaje, número del nivel en el que se encuentra, tiempo transcurrido en segundos y vidas del jugador.
#### Figura 2. Pantalla de primer nivel del juego Mario Invasion
![imagen](https://user-images.githubusercontent.com/85317643/123037024-38c16980-d3ab-11eb-9038-0e2b2b3d43f2.png)
#### Figura 3. Pantalla de segundo nivel del juego Mario Invasion
![imagen](https://user-images.githubusercontent.com/85317643/123037284-a2da0e80-d3ab-11eb-8eb0-ee0ec587ad1e.png)
#### Figura 4. Pantalla de tercer nivel del juego Mario Invasion
![imagen](https://user-images.githubusercontent.com/85317643/123037354-c3a26400-d3ab-11eb-9044-6ed34b1d165a.png)
### **Pantallas de gane/pérdida**
#### En caso de haber llegado el jugador a 60 segundos con mínimo 1 punto de vida en todos los niveles, se mostrará la pantalla de gane (Figura 5), la cual contiene el fondo clásico de victoria de Mario Bros, la frase “Mario wins!”, el nombre que el jugador anotó y la cantidad de puntos que obtuvo en todos los niveles. Asimismo, si los puntos de vida llegan a 0 antes de llegar a los 60 segundos en el nivel que se encuentra en proceso, se mostrará la pantalla de pérdida (Figura 6), la cual contiene los mismos elementos del fondo de gane, a excepción de la frase, ya que en este aparece “INVADED”, haciendo referencia a que Mario fue invadido por sus enemigos magos.
#### Figura 5. Pantalla de gane del juego Mario Invasion
![imagen](https://user-images.githubusercontent.com/85317643/123038525-cc943500-d3ad-11eb-875d-293fe1479e90.png)
#### Figura 6. Pantalla de pérdida del juego Mario Invasion.
![imagen](https://user-images.githubusercontent.com/85317643/123038072-f9941800-d3ac-11eb-9d3b-e5d39c6fdd32.png)
### **Pantallas complementarias**
* La pantalla de información (Figura 7) contiene el fondo clásico de Mario Bros, y escrita la información sobre su producción: país, universidad, carrera, nombre del profesor, nombre del curso y grupo, nombre de la autora, versión del juego y año de producción.
#### Figura 7. Pantalla de información del juego Mario Invasion
![imagen](https://user-images.githubusercontent.com/85317643/123038610-f9484c80-d3ad-11eb-8588-0039bc34c90b.png)
* La pantalla de instrucciones (Figura 8) contiene el fondo clásico de Mario Bros, todo lo que necesita el jugador para entender cómo jugar Mario Invasion, en qué cosiste cada nivel y cómo funciona el puntaje de cada uno.
#### Figura 8. Pantalla de instrucciones del juego Mario Invasion
![imagen](https://user-images.githubusercontent.com/85317643/123038698-1da42900-d3ae-11eb-8fca-9e11207609d5.png)
## _Conclusiones_
* Las pruebas en la funcinalidad y estructura del código facilitaron la detección de problemas y la ejecución del juego creado con Python, Pygame y en el editor de código Visual Studio Code.
* Al final de la sección de resultados, se logra apreciar que la correcta funcionalidad del juego, sí pudo ser cumplida en cada uno de sus niveles.
* Al tener mentalizada la propuesta de la temática y diseño de las pantalla de juego, la implementación de funciones se realizó de una manera más rápida conforme se avanzaba en la creación de niveles y el resto de pantallas.
* A pesar de no haber logrado la implentación del método Quicksort para la pantalla de mejores puntajes, se crearon pantallas que definen cuando un jugador pierde en cada nivel o gana en caso de haber ganado los 3 niveles.
* Gracias a la implementación de la programación orientada a objetos, se facilita el orden, separación, reutilización de código y entendimiento de la lógica del juego a pesar de abarcar una mayor cantidad de código.
## _Recomendaciones_
* En caso de realizar un proyecto en grupo, es recomendable que las personas que lo conformen tengan habilidades de liderazgo para una toma de decisiones definitiva ante algún inconveniente durante el proceso, compromiso (la calidad del proyecto dependerá de la responsabilidad del equipo por las decisiones que se vayan a tomar en su proceso además de determinar el tiempo en el que se realicen avances y roles), escucha (entre los integrantes debe haber reflexión y entendimiento al proponer y recibir sugerencias para la elaboración del proyecto) y capacidad de comunicación para aportar y recibir ideas de tal manera que resulte beneficioso en el proyecto, ya que se depende de los métodos, técnicas y herramientas que se decidan en grupo para su desarrollo.
* El uso de Github como herramienta para el alojamiento de repositorios es recomendable por su capacidad para realizar proyectos colaborativos, ya que se puede controlar y dar funcionamiento de estos en vivo entre grupos de personas. Asimismo, gracias a esta herramienta, durante proyectos, se puede dar seguimiento de errores, buscar información necesaria como apoyo para programar, descargar archivos y en general, facilitar la gestión de estos.
* Al realizar la documentación del proyecto, es recomendable que desde su introducción, se presente de manera excelente el contexto, debido a que seguidamente, al presentar las partes importantes del código, las personas que lleguen a leerlo sepan de qué trata el juego y cómo lo gestionaron sus autores. Asimismo, los resultados deben ir explicados a detalle de acuerdo con las figuras del juego (pantallas) y sus conclusiones y recomendaciones presentadas respectivamente con el proyecto realizado.