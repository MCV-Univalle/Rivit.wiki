Antiguamente se utilizaba una clase llamada GameController, pero más bien remplacé esa clase por una nueva llamda GameManager.

Para cada mini-juego debe haber un "GameManager" que se encarga de "orquestar" todos las partes que compone el juego. Para satisfacer esto sólo deben crear una nueva clase siguiendo esta nomenclatura: **ElNombredeTuJuego**GameManager (sí, todo pegado). Y luego debes hacer que esa clase herede de la clase GameManager. A continuación un ejemplo:

![](https://i.gyazo.com/69c0146edafcce76dea23f1ef820e7fd.png)

GameManager contiene 2 métodos y 1 propiedad abstracta, por lo que deben implementarlos en su clase para que no les de error. A continuación una breve explicación:

* `StartGame()`: que es la primera cosa que se va a ejecutar cuando seleccionen un modo de juego. Osea, básicamente está encargado de hacer que inicie el juego.
* `EndGame()`: Es para asegurarse que todo vuelva a un estado "default" tan pronto se reinicia el juego o se quita. No se usa cuando el juego se termina (osea, cuando pasa a la pantalla de puntaje). 
* `public abstract string Name { get; }` : Es el nombre del minijuego. Se usa para guardar el puntaje en cada mini-juego. Sólamente deben poner `Name { get => "NombreDelJuego" }` y eso es todo.

No olviden que para implementar miembros abstractos deben usar `override` tal como se ve en la imagen que puse arriba.