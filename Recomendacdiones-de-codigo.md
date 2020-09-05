# Algunos conceptos básicos de C# (y Unity)
### Namespace
Utilicen un namespace para todos los scripts de su juego.

### SerializeField
Siguiendo la teoría de la programación orientada a objetos, las variables deben ser privadas. Pero al poner las variables privadas ya no puedo acceder a ellas mediante el editor de Unity. ¿Qué debería hacer? 
Pues utilizar la etiqueta `[SerializeField]`.

```
[SerializeField] private string polloFrito;
```

### Propiedades
Ya saben que es una variable, ¿no?. Pero a que probablemente no saben que es una propiedad.
Pues consultenlo c:

Por ejemplo, este link: [https://www.tutorialesprogramacionya.com/csharpya/detalleconcepto.php?codigo=151&inicio=20](https://www.tutorialesprogramacionya.com/csharpya/detalleconcepto.php?codigo=151&inicio=20)

**No usen getter ni setters**. Osea, las propiedades son el remplazo de los getter y los setter en C#. Por cierto, las propiedades, a diferencia de las variables, son públicas.

### Eventos y delegados
Me da flojera escribir sobre eso, pero es algo bastante útil así que vale la pena que lo estudien un poco. uwu
[https://docs.microsoft.com/es-es/dotnet/standard/events/](https://docs.microsoft.com/es-es/dotnet/standard/events/)

Pues cualquier cosa, me pueden preguntar igual.

# No olviden escribir código usando los estándares de C#.

¿Que si es importante emplear las convenciones?
Por supuesto. Siguiendo un estilo uniforme de programación al que todos estamos ya aconstumbrados, es más fácil comprender los códigos ajenos sin necesidad de gastar tanto tiempo decifrando cosas confusas.

A continuación algunas de las convenciones de C#:

* **Caso pascal:**
 Básicamente mayúscula inicial para cada palabra.
 Usa el caso pascal para el nombre de **clases y de métodos** 

```
public class ClaseShida
{
   public void FuncionShida(int num)
   {
     ...
   }
}
```
También se usa para propiedades

```
public int NumeritoBonito {get; set;}
```

* **Caso camel:** 
Osea, minúscula inicial en la primera palabra, y en las demás mayúscula inicial. Usarlo para **variables** y para parámetros de funciones
```
private bool booleanaFantabulosa;
```

En cuanto a las llaves, el estándar es usarlo tal cual como se muestra en los ejemplos anteriores. Osea, va el nombre de la clase o función, y las llaves se abren en el renglón de abajo. 

Por suerte en Visual Studio Code es muy fácil formatear un código automáticamente presionando ctrl + alt + f, así que aunque no hayan seguido el formato correctol, no hay necesidad de perder tiempo reorganizando todo manualmente.

Otras recomendaciones:
* **Evitar usar abreviaciones en los nombres de las clases, variables, funciones, etc...**
* Procuren que el código sea auto-explicativo. Osea, que se pueda leer como si fuese un libro.

# Otras recomendaciones

* Evitar al máximo usar comentarios.
* Si sientes que tu función está quedando muy larga, es un buen indicativo de que hay que hacer algo...
* Si sientes que tu clase tiene demasiadas responsabilidades, es un buen indicio de que hay que cambiar algo... investiguen sobre el principio de una única responsabilidad, o bien, preguntenme a mí.
* Es normal que a la primera el código quede desorgenado. Si programaron algo con prisa se puede esperar un código desorganizado, pero no tienen que preocuparse mucho por eso. Sin embargo, es una buena práctica pulir el código poco a poco a medida que pasa el tiempo. Tanto por el bien de ustedes, como el de las personas que alguna vez vayan a tocar su código.
* No importa si escriben su código en inglés o en español, pero sean constantes. Osea, si están escribiendo en español, escriban todo en español.
