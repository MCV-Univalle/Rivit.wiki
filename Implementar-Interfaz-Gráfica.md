Para implementar la interfaz gráfica se debe crear una instancia del prefab llamado User Interface (ubicado en Assets/Prefabs/MinigamesUI) dentro de la escena de su juego. El prefab ya incluye un EventSystem dentro de él, el cual es necesario para la correcta ejecución de los eventos en los botones. 

![](https://i.ibb.co/HPt9PLv/Capture.png)

No olvide también crear una instancia del prefab UIAudio dentro de la escena del juego, o de lo contrario posteriormente ocurrirán errores.

A continuación debe crear un objeto llamado "GameModeCarousel", el cual es el encargado del carrusel para mostrar los modos de juego y de la creación en ejecuión de éstos. A éste objeto debe añadirle el script GameModeCarousel.

![](https://i.gyazo.com/8c79c1362109d4fd2450fb6096c9bc69.png)

Posteriormente debe crear los modos de juego. Para crear un modo de juego haga clic derecho en la ventana de Project y busque la opción Create > ScriptableObjects > GameRules

![](https://i.gyazo.com/8cd60ecae1e7d62c3ef2656ac8318808.png)

No se olvide de darle un nombre, una imagen y una descripción a su nuevo modo de juego.
Cree tantos modos de juego como crea necesario, y luego agregelos a la lista "Modos de juego" del objeto GameModeCarousel

![](https://i.gyazo.com/03e280c9a42954a6e4ae11d2ea849fe5.png)

Ahora sí empieza lo bueno

Cree un objeto llamado UIManager, y un script con el mismo nombre.

**Importante:** lo primero que tiene que hacer después de crear el script es hacer una herencia con la clase "UIController", asignarlo a un namespace y hacer la implementación del singleton. En este caso llamaré al namespace "Prueba". A continuación es como se debería ver la primera parte de su script:

![](https://i.gyazo.com/5c8f9d84a12d81df6d38f5f4dedada95.png)

Una vez hecho esto, debe asignarle el script que acaba de crear al objeto GameManager, y posteriormente debe asignar a todos los objetos contenidos en las propiedades de la clase de la siguiente manera:

![](https://i.gyazo.com/4a03936bd22d8a4fe475a31849e51d50.png)

Aclaraciones: debe crear una instancia dentro de la escena de Blur Superficie, la cual se encuentra en la carpeta de assets. Y GameModeCarousel es el objeto que creó en la escena anteriormente. Todos los demás objetos se encuentran dentro ded User Interface y los puede encontrar con su respectivo nombre.

No olvide referenciar los objetos en GameModeCarousel

![](https://i.gyazo.com/4f68d0d5384a2e006c7ec40bec010d64.png)

Para los prefabs tales como ModeButtonPrefab y ScorePrefab no debe crear una instancia de ellos dentro de la escena, sino que debe añadirlos directamente a su respectiva propiedad.

A continuación cree un objeto GameManager y un script llamado GameManager.
**Importante:** similar a el UIManager, no olvide hacer una herencia con GameController, asignar el script a un namespace e implementar el singleton.

![](https://i.gyazo.com/a7a19c29c265dc3e7ab01251595ea4a3.png)

Ya que GameController contiene las siguientes funciones abstractas, usted está **obligado** a implementar estas funciones en su GameManager o de lo contrario saldrá error. 

![](https://i.gyazo.com/2c8ad54f938b55105377356a5e25370f.png)

Aunque las funciones mostradas anteirormente tienen que encontrarse implementadas en su función, usted es libre de ponerle el funcionamiento que quiera. Aquí un ejemplo de su implementación:

![](https://i.gyazo.com/50dae6c5d654a13b091def08900ff0c0.png)

(Nota: Yo creo que ShowGameResults se puede quitar como función abstracta. Luego miro si lo cambio, pero por ahora está así...)

Ahora en la función Start de GameManager es **necesario** hacer la asignación de la propiedad _uiManager, la cual hacemos de la siguiente manera:

![](https://i.gyazo.com/b6380d33a6d6cf11b9a75a55c987d4f8.png)

Y de forma parecida, en la función Start de UIManager debemos asignar la referencia de la propiedad _gameManager

![](https://i.gyazo.com/a5c322ad75bc6ad2202f99906878ee22.png)

En ambos casos debemos invocar la función de la clase padre con base.Start(). De no hacerlo, no se ejecutaría lo que está en la clase padre y podría resultar en errores.

Ahora asigne el script de GameManager a su objeto GameManager, y no olvide ponerle un nombre al juego. :)

¡Y ahora casi todo está listo!
Solo debes asignarle la respectiva función para cada botón en el evento OnClick(), por ejemplo, ExecutePlayButton().

![](https://i.gyazo.com/b5ba42c270ca1b8ed99d2436ef69ea47.png)


### **Continuará (tal vez)**

