Vamos a ver un ejemplo de como crear una aplicación con esta librería. En este ejemplo veremos como crear una ventana de 640x480 pixeles:

```java
public static void main(String[] args) {
	UtilsGL.init("./natives");

	win = new Window(new Context());

	Monitor mon = Monitor.getMonitors().get(0);
	mon.setVideoMode(mon.getVideoModes().get(0));

	win.create(640, 480, "Title");
	win.makeCurrentContext();
	win.swapInterval(0);

	win.live();
}
```

Vamos a ver paso por paso que hace el fragmento de código anterior. En primer lugar, una vez enlazada la librería al classpath de tu proyecto, lo primero que se debe hacer al iniciar el programa es indicarle a UtilsGL donde están las librerías nativas que debe cargar, en este caso están en la carpeta natives:
```java
UtilsGL.init("./natives");
```
Para crear una ventana primero debemos instanciarla. Pare ello el constructor de la clase recibirá un contexto, el cual usaremos uno por defecto:
```java
win = new Window(new Context());
```
Para poder dibujar en una ventana debemos configurarla para que funciones en la pantalla donde vaya a ser mostrada. En este caso la dibujaremos en la primera (y muchas veces única) pantalla de nuestro sistema, en su primera configuración:
```java
Monitor mon = Monitor.getMonitors().get(0);
mon.setVideoMode(mon.getVideoModes().get(0));
```
Una vez configurado todo procederemos a crear la ventana dandole un tamaño y un título:
```java
win.create(640, 480, "Title");
```
Marcamos que las operaciones de dibujo llamadas desde este hilo se realicen en esta ventana y desactivamos la sincronización vertical:
```java
win.makeCurrentContext();
win.swapInterval(0);
```
Y para terminar, ejecutaremos el ciclo de vida de la ventana en este hilo (la siguiente sentencia a esta será ejecutada una vez cerrada la ventana):
```java
win.live();
```