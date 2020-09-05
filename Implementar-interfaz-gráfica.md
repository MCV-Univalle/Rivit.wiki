Implementar la interfaz gráfica es de lo más fácil que hay. Sólamente hay que entrar a Assets/UserInterface/Prefabs y crear una instancia del prefab UserInterface:

![](https://i.gyazo.com/ef231eb627df3faf18fc085689c226bb.png)

Y eso es todo. c:
Eso sí, recuerden que necesitan haber implementado el GameManager para que no les marque error.

¡Ah! Y no se olviden de las instrucciones. En la herarquía de la instancia de la UI buscan "InstructionsScreen" y luego "PageContainer". Luego para cada página de las instrucciones crean una instancia de "PagePrefab" y las asignan como childs del objeto "PageContainer". Pueden cambiarle el texto y agregar imágenes, y lo que quieran. No importa dónde estén ubicación de las páginas o si están activas o inactivas, todo eso se configura automáticamente.

![](https://i.gyazo.com/208ab4c7793e5f0a40b4b13e03d11b91.png)