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
![1000257467](https://github.com/user-attachments/assets/3460ef6e-6871-419a-9540-cad34e2beea5)
![1000257478](https://github.com/user-attachments/assets/d16c91d5-a724-41d3-89de-a4d1bfe4a951)
![1000257478](https://github.com/user-attachments/assets/f3c42ee9-7334-4fcd-9f33-f4ec162fa030)

