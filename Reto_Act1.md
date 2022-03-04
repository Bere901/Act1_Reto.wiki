Para este primer ejercicio se ha realizado lo siguiente:

Desarrollar un programa en Processing que mueva un elemento en una pantalla de 680x680 pixeles. Debe usar las teclas "a, s, d, w" para mover el objeto de izquierda, abajo, derecha y arriba; respectivamente.

Cuando el objeto llegue al límite de la pantalla derecho, el fondo cambia a color rosa
Cuando el objeto llegue al límite de la pantalla izquierdo, el fondo cambia a color morado
Cuando el objeto llegue al límite de la pantalla inferior, el fondo cambia a color café
Cuando el objeto llegue al límite de la pantalla superior, el fondo cambia a color amarillo
Al iniciar la animación, el fondo es de color gris. Cambiará siempre y cuando se cumpla una de las condiciones anteriores.

Deberá entregar su reporte de actividad en github, junto con un video demostrativo.

Siendo este el código, el único inconveniente es que no logré que dejara de pintar mientras se movía el objeto.

Car myCar;

void setup (){
  size (680,680);
  myCar = new Car(color( 255,255,255),0,100,2);
}

void draw () {

myCar.drive_d();
myCar.display();
myCar.drive_i();
myCar.drive_ar();
myCar.drive_ab();
}
class Car {

color c;
float xpos;
float ypos;
float xspeed;

Car(color tempC, float tempXpos, float tempYpos, float tempXspeed){
c = tempC;
xpos = tempXpos;
ypos = tempYpos;
xspeed = tempXspeed;

}
void display () {
rect(xpos,ypos,100,50);
stroke(0);
fill(255,255,255);


  
}
void drive_d () {
  if ((keyPressed == true) && (key == 'd')){
xpos = xpos + xspeed;
if (xpos == 600){
  c = #FFC0CB;
  background (c);
  }
 }  
}
void drive_i () {
  if ((keyPressed == true) && (key == 'a')){
xpos = xpos - xspeed;
if (xpos == 0){
  c = #A530E0;
   background (c);
}
}
}

void drive_ar () {
  if ((keyPressed == true) && (key == 'w')){
ypos = ypos - xspeed;
if (ypos == 0){
  c = #8D4925;
  background (c);
}
}
}

void drive_ab () {
  if ((keyPressed == true) && (key == 's')){
ypos = ypos + xspeed;
if (ypos == 680){
  c = #FFFF00;
  background (c);
}
}
}


//FIN 
}

![image](https://user-images.githubusercontent.com/99983026/156804526-93d0e8aa-f233-49d3-84d9-a5512499f53b.png)

Morado si toca el borde izquierdo.

![image](https://user-images.githubusercontent.com/99983026/156804622-ac6ff2a2-433c-4d82-b6fc-979da9a59d26.png)

Café si toca el borde superior.

![image](https://user-images.githubusercontent.com/99983026/156804709-b29d21b6-9cf5-46a9-8c13-b0e3edcc01e5.png)

Rosa si toca el borde derecho.

![image](https://user-images.githubusercontent.com/99983026/156804784-37a2598c-6896-46c4-ab91-50c87b315b6c.png)

y Amarillo si toca el borde inferior.

y Aquí esta el video demostrativo:

https://youtu.be/GqtGXJ4LUWQ