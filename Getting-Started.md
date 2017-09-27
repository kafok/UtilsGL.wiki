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

Vamos a ver paso por paso que hace el fragmento de código anterior. En primer lugar, una vez enlazada la librería al classpath de tu proyecto, lo primero que se debe hacer al iniciar el programa es indicarle a UtilsGL donde están las librerías nativas que debe cargar:
```java
UtilsGL.init("./natives");
```
En este caso están en la carpeta natives
