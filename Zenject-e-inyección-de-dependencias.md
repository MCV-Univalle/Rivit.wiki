Aunque Zenject es una herramienta muy potente con muchas opciones, en realidad yo casi no sé usarla y en realidad es muy poco necesaria en nuestra proyecto. En parte quería experimentar. Pero tampoco es que sea demasiado difícil de utilizar, así que no se preocupen de eso.

Zenject es un framework para realizar inyección de dependencias automáticamente. ¿Y qué es inyección de dependencias? ¡No se dejen atemorizar por el nombre, que es muy sencillo! Básicamente el mismo editor de Unity ya aplica inyección de dependencias en el momento en el que nosotros arrastramos un objeto a un campo para asignar referencias. En pocas palabras, la inyección de dependencias es dejarle la responsabilidad a una clase de crear sus propias dependencias a algo más.
Por ejemplo, normalmente en programación se ve constructores así:

```
public class Clasesita
{
  private XD xD;
  public Clasesita()
  {
     this.xD = new XD();
  }
}
```

Pero aplicando inyección de dependencias se vería algo como esto:

```
public class Clasesita
{
  private XD xD;
  public Clasesita(XD xD)
  {
     this.xD = xD;
  }
}
```

Así es, estamos dejando a otra clase la responsabilidad de crear un nuevo objeto de la clase `XD`. No es la clase `Clasesita` la que se encarga de esto. De esa manera se puede aumentar la reciclabilidad de una clase y se reduce el fuerte acoplamiento y dependencia entre clases. (Ojo, que tampoco es necesario usar esto todo el tiempo, pero es conveniente saberlo).

Zenject lo que hace es "inyectar" los objetos que requieren las clases de manera automática, librándolas de la responsabilidad de ser ellas mismas quienes tengan que resolver sus dependencias. Con esto vendría a remplazar al Singleton.

Seguro les surjan muchas preguntas con eso, pero cualquier cosa pueden preguntarme. Sin embargo no es mucho lo que ustedes tienen que hacer con esto. Básicamente sólamente utilizo Zenject para inyectar el `GameManager` y `SFXManager`. A continuación les indico el proceso.

Para empezar en la herarquía de su escena presionan clic derecho y buscan la opción Zenject > Scene Context, lo cual crea un nuevo objeto. Buscan en la carpeta Assets/DI el script llamado `Default Installer` y se lo asignan a SceneContext, el objeto que recién se creó. Una vez hecho hasta aquí, en el inspector podrán ver algo así:

![](https://i.gyazo.com/fc188aad60ee7f06a559d8bb608877ad.png)

Deben asignar el GameManager específico de su juego (el cual debe estar heredando de la clase `GameManager`), y listo, ¡Eso es todo!. Después de eso, cada vez que ejecuten la escena Zenject se encargará de inyectar automáticamente el GameManager a las clases que no lo necesitan, y con eso la UI finalmente ya puede funcionar.

A tener en cuenta:
La referencia del GameManager en el DefaultInstaller es una instancia que exita sobre la clase, mientras que SFXManager y BMGManager es la referencia al directa al prefab (y no a una instancia de éste).