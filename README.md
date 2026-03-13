# Fire-Detection-and-Alert-System-using-Arduino
Arduino-based fire detection system using a flame sensor that triggers buzzer and LED alerts for early fire warning.
#define GAS_SENSOR A0
#define BUZZER 8
#define LED 9

int gasValue = 0;
int threshold = 400;   // Adjust based on environment

void setup() {
  pinMode(BUZZER, OUTPUT);
  pinMode(LED, OUTPUT);

  Serial.begin(9600);

  Serial.println("Gas Detection System Started");
}

void loop() {

  gasValue = analogRead(GAS_SENSOR);

  // Print value for graph plotting
  Serial.println(gasValue);

  if(gasValue > threshold)
  {
    digitalWrite(BUZZER, HIGH);
    digitalWrite(LED, HIGH);

    Serial.println("ALERT: Gas Detected!");
  }
  else
  {
    digitalWrite(BUZZER, LOW);
    digitalWrite(LED, LOW);
  }

  delay(500);
}

Uploading 1000257468.mp4…

![1000257467](https://github.com/user-attachments/assets/c588f089-6961-4ed5-904d-5135d0bf7ab8)
![1000257467](https://github.com/user-attachments/assets/17fd0a70-b01f-4104-80ae-bb111d259605)
