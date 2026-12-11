# Haritz Trebol — Tutorial VR de clasificación

**Práctica 04 · Prototipo de interacción y aprendizaje en VR**



## 1\. Descripción del proyecto

Este prototipo enseña a una persona sin experiencia previa en realidad virtual a interactuar con objetos y a clasificarlos mediante una mecánica sencilla: recoger botellas de distintos colores y colocarlas en el contenedor industrial que corresponda.

La escena contiene seis botellas y tres contenedores (rojo, amarillo y azul). Cuando una botella entra en la zona de detección de un contenedor, el sistema compara ambos colores. Si coinciden, la botella queda almacenada automáticamente y se actualiza el progreso. Si no coinciden, se muestra feedback de error y la botella puede volver a intentarse.



## 2\. Ficha de diseño de la mecánica 

### Objetivo

Introducir al usuario en la interacción básica con objetos en VR: reconocer un objeto interactuable, agarrarlo, desplazarlo con la mano y colocarlo en una zona determinada. La clasificación por colores aporta un objetivo fácil de comprender sin necesidad de explicar verbalmente todas las reglas.



### Acciones que aprende y orden

1. **Identificar el objeto inicial.** Al comenzar, una flecha flotante señala una única botella para dirigir la atención del usuario.
2. **Agarrar una botella.** El usuario utiliza el control de agarre configurado en el prototipo. Al registrar la primera captura, la flecha desaparece y se muestra un mensaje positivo.
3. **Transportar e identificar el destino.** El usuario observa el color de la botella y busca el contenedor del mismo color.
4. **Depositar y clasificar.** Al introducir la botella en la zona de detección del contenedor correcto, esta se almacena automáticamente. No se necesita una acción adicional para confirmar la clasificación.
5. **Repetir la acción.** El usuario continúa hasta clasificar las seis botellas y completar la barra de progreso.



### Cómo se comunica qué hacer

La mecánica utiliza señales visuales y feedback contextual para reducir las instrucciones explícitas:

* **Correspondencia por color:** cada botella comparte color con su contenedor de destino. Esta relación comunica visualmente dónde debe colocarse.
* **Flecha inicial:** al comenzar solo se muestra una flecha sobre la botella seleccionada. La flecha desaparece cuando el usuario agarra cualquier botella por primera vez.
* **Ayuda para el primer agarre:** si transcurren 10 segundos sin que el usuario haya agarrado ninguna botella, aparece un mensaje que indica cómo realizar el agarre: doble pulsación de la rueda del ratón (botón central) en la configuración de control actual.
* **Ayuda para encontrar el contenedor:** después de agarrar una botella, si permanece sin clasificar durante 10 segundos, el contenedor del color correspondiente comienza a parpadear. El sistema lleva contadores independientes por color para gestionar varias botellas que necesiten la misma ayuda.
* **Feedback de error:** si se intenta introducir una botella en un contenedor de otro color, el contenedor emite un destello rojo y aparece un mensaje de error.
* **Feedback de acierto:** al clasificar correctamente, el contenedor emite un destello verde, aparece un mensaje positivo y se actualiza el contador y la barra de progreso.



### Recompensa y feedback de finalización

La recompensa es principalmente visual y de progreso: cada clasificación correcta actualiza la barra y el contador. Al completar las seis botellas, los tres contenedores emiten simultáneamente un destello verde durante 5 segundos y aparece el mensaje «¡Has completado el tutorial!».



### Duración estimada

**Entre 3 y 5 minutos**, dependiendo de la familiaridad del usuario con los controles y del tiempo que necesite para clasificar las seis botellas.



### Paso a la experiencia principal

El alcance final de esta entrega se ha centrado en el tutorial de clasificación como experiencia interactiva completa. Al terminar, se muestra el mensaje de finalización y la celebración visual de los tres contenedores. 



## 3\. Tabla de controles

La siguiente tabla refleja la configuración conocida del prototipo. Completa los campos pendientes para que coincidan exactamente con los controles de la versión que se entrega.

|Acción|Control configurado|Comportamiento|
|-|-|-|
|Agarrar una botella|Doble pulsación de la rueda del ratón (botón central), en la configuración actual del simulador|Inicia la interacción de agarre con la botella.|
|Soltar una botella |Doble pulsación de la rueda del ratón (botón central), en la configuración actual del simulador|Permite dejar de sujetar el objeto cuando corresponda.|
|Desplazarse por la escena / teletransportarse|Desplazamiento lento con AWSD y desplazamiento rápido pulsando la rueda del raton|Desplazamiento del usuario por el entorno.|

&#x20;

## 4\. Elementos principales implementados

* **`BP\_Bottle`:** representa cada botella; almacena su color, el estado de clasificación y la lógica de agarre. Al agarrarla inicia el temporizador que puede activar la ayuda para encontrar el contenedor correcto.
* **`BP\_Container`:** detecta la entrada de las botellas, compara `BottleColor` con `ContainerColor`, almacena las que coinciden y muestra feedback visual de acierto o error. También gestiona el parpadeo de ayuda.
* **`BP\_TutorialManager`:** controla el progreso global, registra las botellas clasificadas, gestiona la ayuda inicial de agarre, coordina las ayudas por color y activa la celebración final.
* **`WBP\_TutorialProgress`:** muestra el progreso, el contador de botellas y los mensajes de feedback.
* **`WBP\_GrabHint`:** proporciona la flecha visual que señala la botella inicial.
* **Feedback visual:** destellos verdes para aciertos, rojos para errores, parpadeo del contenedor correcto cuando el usuario necesita ayuda y destello verde simultáneo de los tres contenedores al finalizar.



## 5\. Créditos de modelos 3D

* CAJA: Descargada desde UnrealFab. Autor: Guy in a Poncho. https://www.fab.com/listings/97afc2e8-7971-438d-9794-d863b27542e7
* BOTELLA 1: Descargada desde UnrealFab. Autor: Quixel Megascans.  https://www.fab.com/listings/bb2e9b5c-89d0-4f87-9b6b-29daf030bd2c
* BOTELLA 2: Descargada desde UnrealFab. Autor: DotBetz. https://www.fab.com/listings/b0ac1f5d-9cd1-4ced-9c4f-a827a97cfd05
* PALLET: Descargado desde UnrealFab. Autor: AshenCut. https://www.fab.com/listings/c1a98c17-5379-48b7-b129-216e21b6f423  

&#x20;

