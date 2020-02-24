Para implementar la interfaz gráfica se debe crear una instancia del prefab llamado User Interface (ubicado en Assets/Prefabs/MinigamesUI) dentro de la escena de su juego. El prefab ya incluye un EventSystem dentro de él, el cual es necesario para la correcta ejecución de los eventos en los botones. 

![](https://i.ibb.co/HPt9PLv/Capture.png)

No olvide también crear una instancia del prefab UIAudio dentro de la escena del juego, o de lo contrario posteriormente ocurrirán errores.

A continuación debe crear un objeto llamado "GameModeCarousel", el cual es el encargado del carrusel para mostrar los modos de juego y de la creación en ejecuión de éstos. A éste objeto debe añadirle el script GameModeCarousel.

![](https://i.gyazo.com/8c79c1362109d4fd2450fb6096c9bc69.png)

Posteriormente debe crear los modos de juego. Para crear un modo de juego haga clic derecho en la ventana de Project y busque la opción Create > ScriptableObjects > GameRules

![](https://i.gyazo.com/8cd60ecae1e7d62c3ef2656ac8318808.png)

No se olvide de darle un nombre, una imagen y una descripción a su nuevo modo de juego.
Cree tantos modos de juego como crea necesario, y luego agregelos a la lista "Modos de juego" del objeto  GameModeCarousel
![](https://i.gyazo.com/03e280c9a42954a6e4ae11d2ea849fe5.png)

Ahora sí empieza lo bueno

Cree un objeto llamado UIManager, y un script con el mismo nombre.

**Importante:** lo primero que tiene que hacer después de crear el script es hacer una herencia con la clase "UIController", asignarlo a un namespace y hacer la implementación del singleton. En este caso llamaré al namespace "Prueba". A continuación es como se debería ver la primera parte de su script:

![](https://i.gyazo.com/5c8f9d84a12d81df6d38f5f4dedada95.png)

