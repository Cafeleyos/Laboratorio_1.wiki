Para esta entrega de laboratorio se realizó un diagrama de clases donde se agregaron los métodos propuestos y los necesarios para el desarrollo de estos (se definieron luego de investigar lo que se requería).

![Diagrama de clases final](https://user-images.githubusercontent.com/72894018/107820718-3f7b0880-6d49-11eb-99b5-f4c5784a11a9.png)


Como se puede observar, se agregaron 5 métodos a la clase Robot descritos a continuación: 
1. robotMovement() 
1. detectWallcollision()
1. detectBlocklcollision()
1. detectHome()
1. eatPizza ()

***

**robotMovement()** tiene como objetivo dar movimiento al robot respecto al eje ´x´ y ´y’ utilizando las flechas del teclado. Para esto utilizamos 4 métodos, setLocation, getX y getY y Greenfoot.isKeyDown. *



**detectWallcollision()**, **detectBlocklcollision()** y **detectHome()** utilizan 3 metodos, , setLocation, isTouching y Greenfoot.playSound para detectar cuando el robot está en contacto con alguna de las tres clases definidas (Wall, Home y Block) para devolverlo a su posición inicial mientras reproduce un sonido especifico. *



**eatPizza ()** detecta cuando el robot esta en contacto con una instancia de Pizza (isTouching) para luego quitarla (removeTouching) y emitir un sonido (Greenfoot.playSound). *



Adicionalmente, se crearon 2 atributos con ánimos de hacer que el juego sea para dos jugadores en próximas entregas al definir la posición inicial del robot en dos variables int. 
* private int initialPositionX = 48;
* private int initialPositionX = 50;

Se adjuntan evidencias del juego. 

![image](https://user-images.githubusercontent.com/72894018/107820834-76e9b500-6d49-11eb-9bc0-da965ef04164.png)

![image](https://user-images.githubusercontent.com/72894018/107820884-8f59cf80-6d49-11eb-8986-78994ceebdfa.png)

Si desea conocer mejor como funcionan los métodos creados diríjase a la documentación *

