This design is about using the light sensor to detect whether there is an object passing through. which means blocking the LED light. To give a feedback about the design performance, there is a speaker to give the indication and the motor will run in one direction or stay in equilibrium state. This part of code makes the same function as the car parking field entrance. The motor performs as a barrier and the light sensor find whether a car is there.

In the hide part of the code, there is a tempearture sensor to give the  control of the LED light instead of blocking LED to the light sensor. Then the code performs the function as fire alarm. The temperature sensor gives the signal from the surrounding temperature to the LED. The speaker is to indicate there is a fire emergency while the motor works as a pump to pour water into the room.

    #include <Servo.h> 
    int sensorValue1 = 0; // gives a reading from the light sensor
    // int sensorValue2 = 0;  // gives a reading from the temperature sensor
    float Voltage1 = 0;   // transfer the analog reading to a voltage reading
    float Voltage2 =0; // transfer the analog reading to a voltage reading
    int th = 3;       // the  threshold for the light sensor about whether an object blocks LED
    int pos = 0;      // an variable to control the position of the servo motor
    //int themesitor = 2.4;   // the  threshold for the temperature sensor about whether the temperature is high or not
    Servo myservo;

    // the setup routine runs once when you press reset:

    void setup() {

     // initialize serial communication at 9600 bits per second:
     Serial.begin(9600);

     pinMode(12,OUTPUT);// LED pin

     pinMode(13,OUTPUT);// speaker pin
   
     myservo.attach(3); // servo motor pin

    }

    // the loop routine runs over and over again forever:

    void loop() {

     sensorValue1 = analogRead(A0); // give the analog read from light sensor 
 
     Voltage1 = sensorValue1 * (5.0 / 1023.0);// Calculate voltage
 
     Serial.println(Voltage1); //print out result

     digitalWrite(12,HIGH);// make LED always bright. In fire alarm part, this code will be delete.
     

the following  hidden code performs the control from the temperature sensor to the LED. 

    /*
     sensorValue2 = analogRead(A1);
     Serial.println(Voltage2);

     Voltage2 = sensorValue2 * (5.0 / 1023.0);// Calculate voltage
 

     if(Voltage2< themesitor){    // compare the current temperature with certain temperature
       digitalWrite(12,HIGH);
     
       }

    else{
  
     digitalWrite(12,LOW);
  
    }

    */


The following code is perform: when an object is there

    if(Voltage1>th){
  
      tone(13,300,2000);// the speaker will make noise for 2s in 300Hz.
  
      myservo.write(pos++);    // servo will run in one direction.
            
      delay(1000);     /keep the situation for 1s.
      }
The following code is perform : when there is no object .

    else{
       noTone(13);  // the speaker makes no noise.
         // the following code makes the servo motor stays around a fixed position
       for(pos = 0; pos <= 180; pos += 1) // goes from 0 degrees to 180 degrees 
      {                                  // in steps of 1 degree 
        myservo.write(pos);              // tell servo to go to position in variable 'pos' 
        delay(15);                       // waits 15ms for the servo to reach the position 
      } 
      for(pos = 180; pos>=0; pos-=1)     // goes from 180 degrees to 0 degrees 
      {                                
        myservo.write(pos);              // tell servo to go to position in variable 'pos' 
        delay(15);                       // waits 15ms for the servo to reach the position 
      } 
       }
 
    }