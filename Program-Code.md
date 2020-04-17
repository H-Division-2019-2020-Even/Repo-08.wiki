void setup() {


  // put your setup code here, to run once:


 pinMode(10,OUTPUT);  


  pinMode(11,OUTPUT);


  pinMode(12,INPUT);


  pinMode(21,OUTPUT);


  pinMode(22,OUTPUT);


  pinMode(7,OUTPUT);


  pinMode(8,OUTPUT);


 
  Serial.begin(9600);//for communication between pc and arduino :


}

void loop() {


  int ir=digitalRead(12);//reads input from pin 12 :


  Serial.println(12);//prints the output of the IR sensor :


  if(ir==1)


  {
digitalWrite(10,HIGH);//motor 1 rotate clockwise :


 digitalWrite(11,LOW);//motor 1 rotate clockwise :


 digitalWrite(7,LOW);//motor 2 rotate anticlockwise :


 digitalWrite(8,HIGH);//motor 2 rotate anticlockwise :


 digitalWrite(21,HIGH);//conveyor belt motor start rotating :


 digitalWrite(22,LOW);//conveyor belt motor start rotating :


  }
 else if(ir==0)


 {
 digitalWrite(10,LOW);//motor 1  stops rotating  :


 digitalWrite(11,LOW);//motor 1 stops rotating :


 digitalWrite(7,LOW);//motor 2 stops rotating  :


 digitalWrite(8,LOW);//motor 2  stops rotating  :


 digitalWrite(21,LOW);//conveyor belt motor start rotating :


 digitalWrite(22,LOW);//conveyor belt motor start rotating :
 
 }
 
}