
void setup() {
  
  // put your setup code here, to run once:


 pinMode(2,OUTPUT);

  pinMode(3,OUTPUT);

  pinMode(13,INPUT);

  pinMode(4,OUTPUT);

  pinMode(5,OUTPUT);

  pinMode(6,OUTPUT);

  pinMode(7,OUTPUT);
 
  
Serial.begin(9600);//for communication between pc and arduino :
}


void loop() {
  
int ir=digitalRead(13);//reads input from pin 12 :
  
Serial.print(ir);//prints the output of the IR sensor :
 
 if(ir==0)
  {
	
digitalWrite(6,HIGH);//motor 1 rotate clockwise :

 	digitalWrite(7,LOW);//motor 1 rotate clockwise :

 	digitalWrite(4,LOW);//motor 2 rotate anticlockwise :

 	digitalWrite(5,HIGH);//motor 2 rotate anticlockwise :

 	digitalWrite(2,HIGH);//conveyor belt motor start rotating :

 	digitalWrite(3,LOW);//conveyor belt motor start rotating :

  }
 if(ir==1)
 {
 	
         digitalWrite(6,LOW);//motor 1  stops rotating  :

 	digitalWrite(7,LOW);//motor 1 stops rotating :

 	digitalWrite(4,LOW);//motor 2 stops rotating  :

 	digitalWrite(5,LOW);//motor 2  stops rotating  :

 	digitalWrite(2,LOW);//conveyor belt motor start rotating :

 	digitalWrite(3,LOW);//conveyor belt motor start rotating :

 
 }
 
}