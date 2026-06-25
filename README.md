# automatic-Door-code-generator
Automate firmware generation for sensor-driven automatic doors. Input your hardware specs, output ready-to-flash C++/Arduino code!



#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <Keypad.h>
#include <ESP32Servo.h>

// --- Pin Definitions ---
static const int servoPin = 18;
const int trigPin = 5;
const int echoPin = 19;
const int buzzerPin = 23;

// --- Variables ---
long duration;
int distance;
const int safetyDistance = 20; 
bool alarmActive = false; // This tracks if the wrong PIN was entered

Servo servo1;
LiquidCrystal_I2C lcd(0x27, 16, 2);

// --- Keypad Setup ---
const byte ROWS = 4; 
const byte COLS = 4; 
char keys[ROWS][COLS] = {
  {'1','2','3','A'},
  {'4','5','6','B'},
  {'7','8','9','C'},
  {'*','0','#','D'}
NEW SKETCH

};
byte rowPins[ROWS] = {13, 12, 14, 27}; 
byte colPins[COLS] = {26, 25, 33, 32}; 

Keypad keypad = Keypad(makeKeymap(keys), rowPins, colPins, ROWS, COLS);

String inputPassword = "";
const String correctPassword = "1111"; 

void setup() {
  Serial.begin(115200);
  lcd.init();
  lcd.backlight();
  showIdleMessage();

  servo1.attach(servoPin);
  pinMode(trigPin, OUTPUT); 
  pinMode(echoPin, INPUT);
  pinMode(buzzerPin, OUTPUT);

  digitalWrite(buzzerPin, LOW);
}

void loop() {
  // --- CONDITION: Only run Sonar if alarmActive is true ---
  if (alarmActive) {
    // Your requested block of code:
    digitalWrite(trigPin, LOW);
    delayMicroseconds(2);
    digitalWrite(trigPin, HIGH);
    delayMicroseconds(10);
    digitalWrite(trigPin, LOW);
    duration = pulseIn(echoPin, HIGH);
    distance = duration * 0.034 / 2;

    Serial.print("Alarm Active - Distance: ");
    Serial.print(distance);
    Serial.println(" cm");

    if (distance > 0 && distance <= safetyDistance) {
      digitalWrite(buzzerPin, HIGH); 
    } else {
      digitalWrite(buzzerPin, LOW);  
    }
    delay(100); 
  }

  // --- Keypad Logic ---
  char key = keypad.getKey();
  if (key) {
    if (key == '#') {
      checkPassword();
    } else if (key == '*') {
      // Pressing '*' resets the password and turns OFF the alarm mode
      inputPassword = "";
      alarmActive = false; 
      digitalWrite(buzzerPin, LOW);
      showIdleMessage();
    } else {
      inputPassword += key;
      lcd.setCursor(inputPassword.length() - 1, 1);
      lcd.print("*"); 
    }
  }
}

void showIdleMessage() {
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("Enter PIN:");
}

void checkPassword() {
  lcd.clear();
  if (inputPassword == correctPassword) {
    alarmActive = false; // Turn off sonar alarm if correct PIN entered
    digitalWrite(buzzerPin, LOW);
    
    lcd.print("PIN Correct!");
    {for(int posDegrees = 0; posDegrees <= 180; posDegrees++) {
      servo1.write(posDegrees);
      delay(15);
    }
    delay(3000);
    for(int posDegrees = 180; posDegrees >= 0; posDegrees--) {
      servo1.write(posDegrees);
      delay(15);
    } 
    }
  } else {
    // --- INCORRECT PIN: Trigger the sonar condition ---
    lcd.print("Wrong PIN!");
    lcd.setCursor(0, 1);
    lcd.print("Alarm Armed!");
    alarmActive = true; 
    delay(2000);
  }
  
  inputPassword = "";
  showIdleMessage();
}
