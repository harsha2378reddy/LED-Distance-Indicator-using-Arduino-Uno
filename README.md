# LED-Distance-Indicator-using-Arduino-Uno

/*
  Ultrasonic Distance Indicator using 7 LEDs

  Created by: Hani's Experiments

  Copy and paste the entire code for the best result.
*/

const int trigPin = 11;
const int echoPin = 12;

// LED pins
const int LED1 = 2;
const int LED2 = 3;
const int LED3 = 4;
const int LED4 = 5;
const int LED5 = 6;
const int LED6 = 7;
const int LED7 = 8;

// Distance limits for each LED (EDIT THESE VALUES)
const int LED1_DIST = 5;
const int LED2_DIST = 7;
const int LED3_DIST = 10;
const int LED4_DIST = 15;
const int LED5_DIST = 17;
const int LED6_DIST = 20;
const int LED7_DIST = 25;

long duration;
int distance;

void setup() {
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);

  pinMode(LED1, OUTPUT);
  pinMode(LED2, OUTPUT);
  pinMode(LED3, OUTPUT);
  pinMode(LED4, OUTPUT);
  pinMode(LED5, OUTPUT);
  pinMode(LED6, OUTPUT);
  pinMode(LED7, OUTPUT);

  Serial.begin(9600); // View distance in Serial Monitor
}

void loop() {
  // Send ultrasonic trigger pulse
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);

  // Read echo time
  duration = pulseIn(echoPin, HIGH);

  // Convert time to distance (cm)
  distance = (duration / 2) / 29.1;

  Serial.print("Distance: ");
  Serial.print(distance);
  Serial.println(" cm");

  // LED 1
  if (distance <= LED1_DIST) digitalWrite(LED1, HIGH);
  else digitalWrite(LED1, LOW);

  // LED 2
  if (distance <= LED2_DIST) digitalWrite(LED2, HIGH);
  else digitalWrite(LED2, LOW);

  // LED 3
  if (distance <= LED3_DIST) digitalWrite(LED3, HIGH);
  else digitalWrite(LED3, LOW);

  // LED 4
  if (distance <= LED4_DIST) digitalWrite(LED4, HIGH);
  else digitalWrite(LED4, LOW);

  // LED 5
  if (distance <= LED5_DIST) digitalWrite(LED5, HIGH);
  else digitalWrite(LED5, LOW);

  // LED 6
  if (distance <= LED6_DIST) digitalWrite(LED6, HIGH);
  else digitalWrite(LED6, LOW);

  // LED 7
  if (distance <= LED7_DIST) digitalWrite(LED7, HIGH);
  else digitalWrite(LED7, LOW);

  delay(100);
}
