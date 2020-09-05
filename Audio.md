¡Ahora todos compartiremos las mismas bibliotecas de audio!
Lo que quiere decir que no hace falta que programen un "AudioManager" o algo así para cada uno de sus juegos. Sólamente dirijanse a la carpeta Assets/Audio y encontrarán un prefab llamado `SFXManager` (y otro que es `BGMManager()` aunque en realidad aún no lo he creado aún). Lo único que deben hacer es asignar ese prefab (osea, **sin crear una instancia nueva**) al Default Installer en el SceneContext de su minijuego. Ver la página de Zenject e Inyección de Dependencias para más información.

![](https://i.gyazo.com/20212512efa3df6e4b27caeaea1f7f72.png)

Y luego para hacer una referencia en su clase sólo debe poner lo siguiente (no olvidar importar la librería de Zenject): 

```
[Inject (Id="SFXManager")] private AudioManager SFXManager;
```

Ya con eso, Zenject se encargará automáticamente de crear una nueva instancia del prefab de SFXManager y asignarla a todas las clases que contienen esa lo escrito anteriormente.

Para reproducir un audio en específico de los que ya están agregados a la biblioteca sólo necesitan utilizar la función `PlayAudio(string name)`. A continuación un ejemplo:

```
SFXManager.PlayAudio("Correct");
```

## Agregar más audios a la biblioteca de audios

Agreguen los audios dentro de Assets/Audio/SFX y ponganle un nombre al archivo fácil de diferenciar. Ahora abran el prefab de SFX y buscan el componente  AudioManager que contiene un diccionario de todos los audios. A la izquierda está el nombre del audio, y a la derecha la referencia al archivo del audio.

![](https://i.gyazo.com/e4074cb0cce9d14c10b0015175759e2b.png)

Sólamente cliqueen el botoncito del "+" y arrastren el nuevo audio y asígnenle un nombre. No importa si este es en inglés o en español.