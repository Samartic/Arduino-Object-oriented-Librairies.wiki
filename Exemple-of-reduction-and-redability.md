![image](https://github.com/Samartic/Arduino-Object-oriented-Librairies/assets/113354976/e27fa5da-4fb1-486b-a9e6-f8142def4d3a)
## Here's are an exemple of dealing with 2 joysticks on a arduino that you might see in most tutorial and exemple

```cpp

// just 2 joysticks and mapping the data

// setup the pin
#define j1_axisx A0
#define j1_axisy A2
#define j1_button A3
#define j2_axisx A4
#define j2_axisy A5
#define j2_button A6

int j1_count = 0;
int j2_count = 0;
// just for the void setup getting easier even if most people will do it manually
byte input[] = {j1_axisx, j1_axisy, j1_button, j2_axisx, j2_axisy, j2_button};


void setup(){

// setup as input with for loop 
  for (int i = 0; i < sizeof(input); i++){
    pinMode(i, INPUT);
  }

/* but most people in tutorial goes like:
pinMode(j1_axisx, INPUT);
pinMode(j1_axisy, INPUT);
...
*/

}
void loop(){

// getting the reading
  long j1_bruteX = analogRead(j1_axisx);
  long j1_mappedX = map(j1_bruteX, 0,1023,-100,100);
  long j1_brutey = analogRead(j1_axisy);
  long j1_mappedy = map(j1_brutey, 0,1023,-100,100);
  bool j1_button_status = digitalRead(j1_button);
 
  if (j1_button_status == HIGH) { // has been pressed which for electronical newbie might be confusing
    j1_count++;
  }
   // other way count = (j1_button_status == HIGH) ? count++:count;
  if (j1_button_status % 2 != 0){
    bool j1_isengaged = 0;
  }
  else {
    bool j1_isengaged = 1;
  }
  //bool isengaged = (count % 2 != 0)? True: False;
//here come the second one 
  long j2_bruteX = analogRead(j2_axisx);
  long j2_mappedX = map(j2_bruteX, 0,1023,-100,100);
  long j2_brutey = analogRead(j2_axisy);
  long j2_mappedy = map(j2_brutey, 0,1023,-100,100);
  bool j2_button_status = digitalRead(j2_button);
 
  if (j2_button_status == HIGH) { // has been pressed which for electronical newbie might be confusing
    j2_count++;
  }
   // other way count = (j2_button_status == HIGH) ? count++:count;
  if (j2_button_status % 2 != 0){
    bool j2_isengaged = 0;
  }
  else {
    bool j2_isengaged = 1;
  }
  //bool isengaged = (count % 2 != 0)? True: False;

}
```
50 lines and i didn' even start trying doing some logic for the potentiometer value and i made a for  loop that most forgot

# Now Here's with the joystick library that is litterally more than half of the lenght 

```cpp
#include "Joystick.h"

// define and declare:
Joystick j1(A0, A2, A3);
Joystick j2(A4, A5, A6);

void setup(){
  // remember the list of pinmode
  j1.begin();
  j2.begin();

  /* also 
  for (int i = 0; i<sizeof(Joystick); i++){
    joystick[i].begin(); 
  }if put in array
*/
}
void loop(){
  j1.update();
  j2.update();

  j1.x.brute; // brute of axis x
  j1.x.mapped; // mapped of x 

  j1.sel.isengage; // already there
}
```