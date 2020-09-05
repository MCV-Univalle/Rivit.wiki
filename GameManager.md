Antiguamente se utilizaba una clase llamada GameController, pero más bien remplacé esa clase por una nueva llamda GameManager.

Para cada mini-juego debe haber un "GameManager" que se encarga de "orquestar" todos las partes que compone el juego. Para satisfacer esto sólo deben crear una nueva clase siguiendo esta nomenclatura: **ElNombredeTuJuego**GameManager (sí, todo pegado). Y luego debes hacer que esa clase herede de la clase GameManager. A continuación un ejemplo:

![](https://i.gyazo.com/69c0146edafcce76dea23f1ef820e7fd.png)

GameManager contiene 2 métodos y 1 propiedad abstracta, por lo que deben implementarlos en su clase para que no les de error. A continuación una breve explicación:

* `StartGame()`: que es la primera cosa que se va a ejecutar cuando seleccionen un modo de juego. Osea, básicamente está encargado de hacer que inicie el juego.
* `EndGame()`: Es para asegurarse que todo vuelva a un estado "default" tan pronto se reinicia el juego o se quita. No se usa cuando el juego se termina (osea, cuando pasa a la pantalla de puntaje). 
* `public abstract string Name { get; }` : Es el nombre del minijuego. Se usa para guardar el puntaje en cada mini-juego. Sólamente deben poner `Name { get => "NombreDelJuego" }` y eso es todo.

No olviden que para implementar miembros abstractos deben usar `override` tal como se ve en la imagen que puse arriba.

A continuación algunos otras funcionalidades contenidas dentro de `GameManager`
* Para aumentar el puntaje sólo deben llamar a la propiedad `Score`.
* Para terminar el juego y pasar a la pantalla de puntaje invocar la función `NotifyGameOver()` (admito sugerencias de otro nombre para esta función uwu)
* Esto es opcional, pero si quieren triggerear un evento cuando inicio o finalice el juego pueden invocar las funciones `CallStartGameEvent()` y `CallEndtGameEvent()`. Cada función llama a los eventos `startGame` y `endGame` respectivamente.

## Game Mode

Adicionalmente, **deben crear una clase para cada modo de juego que quieran implementar.** Sólamente crean una clase con el nombre de su modo de juego, y hacen que herede de `GameMode`.

`GameMode` contiene dos funciones abstracta que deben implementar:

* `SetVariables()`: Esta función se invoca en el momento que es escogido un modo de juego. Es para que el juego se configure a las características iniciales respectivas al modo de juego seleccionado. Por ejemplo, en el juego de Melodía Melódica en esta función se establece la velocidad inicial en el que se reproduce la melodía, y en el minijuego de Cuenta Ranas se establece varias variables como la velocidad o el número de ranas que están saltando simultaneamente.

* `IncreaseDifficulty(int score)`: Esta función por defecto es invocada siempre que el valor de `Score` cambie. La idea es que entre mayor puntaje cambien las variables del juego para hacerlo más difícil. Por ejemplo en Melodía Melódica aumenta la velocidad entre mayor sea el puntaje. Esta función se pueda modificar para ser llamada en otras situaciones y no necesariamente siempre que el valor del puntaje cambia. Por ejemplo, en Cuenta Ranas lo tengo programado para que la dificultad cambie con el número de la ronda actual sin importar el puntaje.

![](https://i.gyazo.com/f06e12bc6afb5d4904c8195ac0308eda.png)
![](https://i.gyazo.com/9fdbfb5d59a65b26f214522a398645c1.png)


También para cada clase de modo de juego deben agregar un Scriptable Object que contiene la imagen, el nombre y la descripción de éste. Para crear uno, en el navegador presionen clic derecho, y seleccionan la opcion Create > Rivit > GameModeButton.

![](https://i.gyazo.com/8cc4dd8317ff4cde59bfca2dec8dbe08.png)

Luego para cada clase del modo de juego deben crear un objeto en la escena, y agregar el Scriptable Object que hicieron al campo "Mode Button".

![](https://i.gyazo.com/f03f3440dc6d440202f1c9f0a1a6d3c7.png)

Una vez habiendo llegado hasta aquí, lo único que falta es agregar cada modo de juego en el GameManager de su escena.

![](https://i.gyazo.com/89478785e5821c9908fb1d33d4fda4c6.png)