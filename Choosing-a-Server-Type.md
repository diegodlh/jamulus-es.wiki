# Elegir un Tipo de Servidor
( [en](https://github.com/corrados/jamulus/wiki/Choosing-a-Server-Type) | es )

[Inicio](Home) \> [Ejecutar un Servidor](Running-a-Server) \> Tipos de Servidor

**Puedes ejecutar tu servidor en uno de tres "modos" (bien en casa o en un host de terceros):**

### Público
Tu servidor aparecerá en la lista del **servidor central** que los clientes utilizan por defecto. Los músicos ya pueden ver y conectarse a tu servidor. No es estricamente necesario ejecutarlo como un servidor público. Ver [Privado](#Privado), abajo.

![PublicServer](https://user-images.githubusercontent.com/4561747/79310856-7e0b2100-7ef4-11ea-9511-b2e3339cab6f.png)

Este modo se activa con la casilla de "Mi Servidor es Público" y (opcionalmente) rellenando los campos de información sobre tu servidor.

Cuando se ejecuta sin GUI ("headless"), lo siguiente configuraría un servidor público:

~~~
Jamulus --nogui --server \
        --centralserver géneroServidor:puerto \
        --serverinfo "nombreDeTuServidor;tuCiudad;[ID País]"
~~~

**Nota**: **No** es necesario abrir puertos ni realizar ninguna configuración del router para habilitar un servidor público.

***


(Ver también [Opciones de Línea de Comandos](Command-Line-Options))

### Privado
Debes proporcionar a los músicos la dirección de tu servidor para que puedan conectar sus clientes. Ver también [Ejecutar un Servidor Privado](Running-a-Private-Server) para ver lo necesario para que otros se conecten a él.

![PrivateServer](https://user-images.githubusercontent.com/4561747/79310944-9f6c0d00-7ef4-11ea-9d8a-ecb0e668c22d.png)

Este modo se habilita desactivando "Mi Servidor es Público".

Cuando se ejecuta sin GUI ("headless"), lo siguiente configuraría un servidor privado:

`Jamulus --nogui --server`

(Ver también [Opciones de Línea de Comandos](Command-Line-Options))

### Central
Configurar tu servidor como un Servidor Central solo necesita hacerse en circunstancias especiales (por ej. para eventos online o asociaciones musicales). La mayoría de las personas pueden ignorar este tipo.

Para ver servidores listados por un servidor central personalizado, los músicos deben introducir la dirección en el campo "Servidor Central Personalizado" de su cliente. Los músicos que utilizan un servidor central personalizado verán entonces una lista en Configuración de Conexión que es gestionada por ese servidor central.

Los operadores de servidores también pueden registrarse con tu servidor central personalizado para que los suyos aparezcan en tu lista de servidores, estableciéndolo con la opción de `--centralserver`.

Para ejecutar un servidor como central, se debe configurar con `--centralserver localhost` en lugar de cualquier otro valor. En general, también añade `--pingservers`.

Si quieres controlar qué servidores pueden registrarse con tu servidor central, puedes habilitar una lista blanca con la opción de línea de comandos `--listfilter`. Ver la [página de opciones de la línea de comandos](Command-Line-Options) para más información sobre esta característica.

Si hay ciertos servidores que siempre quieres listar (estén o no online, o registrados o no), esto se puede hacer con la opción extendida `--serverinfo`, con las entradas adicionales que son valores fijos. Ver la [página de opciones de la línea de comandos](Command-Line-Options) para más información sobre esta característica.

***

Ver también [Opciones de Línea de Comandos](Command-Line-Options) para ver otros parámetros que se pueden establecer.
