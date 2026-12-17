#include <Servo.h>

Servo lidServo;

const int trigPin = 9;
const int echoPin = 10;
const int servoPin = 6;

// Distance threshold in centimeters to trigger the lid
const int distanceThreshold = 20; 

long duration;
int distance;

void setup() {
  lidServo.attach(servoPin);
  lidServo.write(0); // Ensure lid starts in closed position
  
  pinMode(trigPin, OUTPUT);
  pinMode(echoPin, INPUT);
  
  Serial.begin(9600);
}

void loop() {
  // Clear the trigPin
  digitalWrite(trigPin, LOW);
  delayMicroseconds(2);
  
  // Send a 10 microsecond pulse to trigger
  digitalWrite(trigPin, HIGH);
  delayMicroseconds(10);
  digitalWrite(trigPin, LOW);
  
  // Read echo duration and calculate distance in cm
  duration = pulseIn(echoPin, HIGH);
  distance = duration * 0.0343 / 2;

  // Check if hand/object is within threshold distance
  if (distance > 0 && distance <= distanceThreshold) {
    lidServo.write(90); // Open lid (adjust angle if needed)
    delay(3000);        // Keep open for 3 seconds
  } else {
    lidServo.write(0);  // Close lid
  }
  
  delay(100); // Short delay between sensor checks
}
