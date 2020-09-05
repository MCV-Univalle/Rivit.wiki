¡Ahora todos compartiremos las mismas bibliotecas de audio!
Lo que quiere decir que no hace falta que programen un "AudioManager" o algo así para cada uno de sus juegos. Sólamente dirijanse a la carpeta Assets/Audio y encontrarán un prefab llamado `SFXManager` (y otro que es `BGMManager()` aunque en realidad aún no lo he creado aún). Lo único que deben hacer es asignar ese prefab (osea, **sin crear una instancia nueva**) al Default Installer en el SceneContext de su minijuego.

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