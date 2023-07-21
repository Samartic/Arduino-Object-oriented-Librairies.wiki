![image](https://github.com/Samartic/Arduino-Object-oriented-Librairies/assets/113354976/e27fa5da-4fb1-486b-a9e6-f8142def4d3a)
For what I do see in ARDUINO do we know code sheet and tutorials is not from a bad habit it's just that ARDUINO enthusiastic doesn't know really how to codes they are very logical persons who finds a part of a code or tutorials and then try to rearrange codes from those tutorial to fit their logic in their mind but that goes wrong because that makes happen some overload of lines where we are loosing the bright idea of the project were So here's a couple of tips to reduce the number of line in your codes an also get better practice.

First if you have a lot of components in your project to manage put all the inputs in a array. And I'm sure that more of you doesn't even know what is in array my boyfriend told me that it was a straight of the lads so a string alpha leads but an array it just a table of one row that you can eater it in so then in your voice setup you can do a four looks that will in globes are you inputs and maybe another ones for your outputs so put those pin in array if you have more than two or three.

## Do 
```cpp
byte input[] = {pin1,pin2,pin3};
void setup(){
for (int I = 0; I < sizeof(input); i++){
pinMode(I, INPUT);
}
## DON’T
```cpp
pinMode(pin2, INPUT);
pinMode(pin3, INPUT);
pinMode(pin4, INPUT);
pinMode(pin5, INPUT);
pinMode(pin6, INPUT);
pinMode(pin7, INPUT);
…..
```
The second one be to learn to do functions function are little blocks of the code that might or might not returns and value learning to do so will makes your main void loop()look more readable.
## Do 
```cpp
/…
long get_forces(long x, long y);
void setup(){
for (int I = 0; I < sizeof(input); i++){
pinMode(I, INPUT);
}
void loop() {
/…
forces = get_force(x, y);
/…
}
long get_force(long x, long y){
if (abs(x) > abs(y)){
return x;
}
else {
return y;
}
```
## DON’T
```cpp 
void loop()
if (x > y) {
	long force = x;
else{
	long force = y;

```
Note that this is a simple exemple of a function that could have also been remplace by the syntax below because of it. If was more for illustration matter.
```cpp
long forces = (abs(x) > abs(y) ? x: y;
```
But if you want go look in this code the get_angle() method in my joystick library [here](https://github.com/Samartic/Arduino-Object-oriented-Librairies/blob/main/Joystick/raw/Joystick.cpp). You’ll understand rapidily that putting that into my loop() would start to make the code very heavy and why might lost what was the main idea.

Don't be shy functions inside a function if you don't need the original value like map an analog read if you never ever gotten me the analog reboot data then instead of burning in variables an allowing space for a variable that you'll never gonna use other than to map it up afterwards just map the function so you can put that way
```cpp

axisX = map(analogRead(mypin),0,1023,-100,100);
```
Uses class or library
Class is a mold to create object. Those objects can have attributes. A class Person could include a String (char* c[]) name and a int age. That is a great way to abstract some of the code and classify variable.

To wrap things up. Keep your code meaningful, and short. That way you’ll reduce the odds of making bugs, it’ll be way easier to debug it and you won’t be lost in a roadmap of unnecessary variable. Remember that the more line you have the more semi-colons you might forget. That’s why programmer use class and function to module their code, abstract the unnecessary. Make it readable and classify the variable. Make use of my library for that matter. 


