## Subsystem name :-Traversing unit

### Program for Traversing unit.

void setup() {

pinMode(10,OUTPUT);

pinMode(9,OUTPUT);

pinMode(8,OUTPUT);

pinMode(7,OUTPUT);

pinMode(14,INPUT);

Serial.begin(9600);

}

void loop() {


char a=Serial.read();

char b=digitalRead(14);

Serial.println(b);

if(b==1)

{

if(a=='L') -------> If the user gives input as L the bot will move in the left direction.

{

Serial.println(a);

digitalWrite(10,LOW);

digitalWrite(9,LOW);

digitalWrite(8,HIGH);

digitalWrite(7,LOW);

}

else if(a=='R') -------> If the user gives the input as R the bot will move in the right direction.

{

Serial.println(a);

digitalWrite(10,HIGH);

digitalWrite(9,LOW);

digitalWrite(8,LOW);

digitalWrite(7,LOW);

}

}

else if(b==0)

{

if(a=='X') -------> If the user gives input as X the bot will stop moving.

{

Serial.println(a);

digitalWrite(10,LOW);

digitalWrite(9,LOW);

digitalWrite(8,LOW);

digitalWrite(7,LOW);

}

else if(a=='S') -------> If the user gives input as S the bot will start moving in forward direction.

{

Serial.println(a);

digitalWrite(10,HIGH);

digitalWrite(9,LOW);

digitalWrite(8,HIGH);

digitalWrite(7,LOW);

}

}

![](https://github.com/K-Division-2019-2020-Even/Repo-04/blob/master/Screenshot%20(2020-04-15-16-58-38-97).png?raw=true)
