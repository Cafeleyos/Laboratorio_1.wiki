## Primera entrega del laboratorio

***

### Preguntas Propuestas: 

**1. Definiciones:**
* Tipos más específicos de una clase.
--Objetos
* Plantilla que define la esencia de un objeto, como su apariencia, sus características y su movimiento.
--Clase
* Clase más genérica y global de un grupo de clases.
--Superclase o clase padre 
* Objeto de la clase.
--Instancia.
* Convierte el código fuente en un código de máquina que la computadora puede entender. Esto garantiza que haya agregado el código fuente o la clase correctamente antes de continuar.
--Compilador
* Define lo que todas las instancias de cada clase son capaces de hacer. El comportamiento de cada instancia está determinado por el código fuente de su clase.
--Método
* Tipo de método especial que se ejecuta automáticamente cuando se crea una nueva instancia de la clase.
--Constructor.
* Palabra clave que indica que se está creando un nuevo objeto.
--Instanciar

***

**2. Fases para el desarrollo de una aplicación software:**

1. **Requisitos**: En esta etapa es donde se conoce que es lo que necesita el cliente, que espera del programa, en cuanto tiempo lo necesita, etc.

1. **Análisis**: se procede a considerar que es lo que se necesita construir para cumplir con los requerimientos brindados.

1. **Diseño**: en este apartado se comienza a diagramar el programa para llegar al punto que considera cómo se va a realizar. 

1. **Construcción**: en este se genera el programa teniendo en cuenta el diseño planteado.

1. **Pruebas**: finalmente, esta fase tiene como objetivo inspeccionar el programa realizado para mejorar y corregir con ánimos de cumplir con los requerimientos propuestos de manera eficiente y eficaz. 

***

Como primera entrega se crearon 6 subclases de Actor descritas a continuación
* Block 
* Home 
* Pizza
* Robot 
* ScorePanel
* Wall 


A todas ellas se les asocio una imagen propuesta por el profesor y para la clase de block se agrego una rotación constante por medio del método "turn" y "act" heredado por la clase Actor. Así mismo se creo una subclase de World llamada RobotWorld donde se agregaron las instancias de las sub clases mencionadas anteriormente utilizando el método `addObject​(Actor object, int x, int y)` heredado y también una imagen de fondo. Los resultados se evidencian en las siguientes imágenes.


![image](https://user-images.githubusercontent.com/72894018/106824157-2e970c80-6650-11eb-9b78-60ebb604e841.png)

![image](https://user-images.githubusercontent.com/72894018/106824415-c72d8c80-6650-11eb-802a-e536f0131c49.png)

 


