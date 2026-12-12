# wowki-smart-keypad-lock
this is create by madhulak
#include <Keypad.h>
#include <Wire.h>
#include <LiquidCrystal_I2C.h>
#include <Servo.h>

// LCD
LiquidCrystal_I2C lcd(0x27, 16, 2);

// Servo
Servo lockServo;

// Pins
const int servoPin = 10;
const int greenLED = 11;
const int redLED = 12;
const int buzzer = 13;

// Password
String password = "1234";
String enteredPassword = "";

// Keypad setup
const byte ROWS = 4;
const byte COLS = 4;

char keys[ROWS][COLS] = {
  {'1','2','3','A'},
  {'4','5','6','B'},
  {'7','8','9','C'},
  {'*','0','#','D'}
};

byte rowPins[ROWS] = {2, 3, 4, 5};
byte colPins[COLS] = {6, 7, 8, 9};

Keypad keypad = Keypad(
  makeKeymap(keys),
  rowPins,
  colPins,
  ROWS,
  COLS
);

void setup() {
  Serial.begin(9600);

  pinMode(greenLED, OUTPUT);
  pinMode(redLED, OUTPUT);
  pinMode(buzzer, OUTPUT);

  lockServo.attach(servoPin);
  lockServo.write(0);  // Locked position

  lcd.init();
  lcd.backlight();

  lcd.setCursor(0, 0);
  lcd.print(" SMART DOOR LOCK");
  lcd.setCursor(0, 1);
  lcd.print("Enter Password");

  digitalWrite(greenLED, LOW);
  digitalWrite(redLED, LOW);
}

void loop() {
  char key = keypad.getKey();

  if (key) {

    // Clear password
    if (key == '*') {
      enteredPassword = "";
      lcd.clear();
      lcd.print("Password Cleared");
      delay(800);
      showScreen();
    }

    // Check password
    else if (key == '#') {

      if (enteredPassword == password) {
        unlockDoor();
      }
      else {
        wrongPassword();
      }

      enteredPassword = "";
      delay(1500);
      showScreen();
    }

    // Enter digits
    else if (key >= '0' && key <= '9') {

      if (enteredPassword.length() < 8) {
        enteredPassword += key;

        lcd.setCursor(0, 1);
        lcd.print("                ");
        lcd.setCursor(0, 1);

        for (int i = 0; i < enteredPassword.length(); i++) {
          lcd.print("*");
        }
      }
    }
  }
}

void unlockDoor() {
  lcd.clear();
  lcd.print("Access Granted");
  lcd.setCursor(0, 1);
  lcd.print("Door Unlocked");

  digitalWrite(greenLED, HIGH);
  digitalWrite(redLED, LOW);
  tone(buzzer, 1500, 150);

  lockServo.write(90);
  delay(5000);

  lockServo.write(0);

  digitalWrite(greenLED, LOW);
}

void wrongPassword() {
  lcd.clear();
  lcd.print("Access Denied");
  lcd.setCursor(0, 1);
  lcd.print("Wrong Password");

  digitalWrite(redLED, HIGH);
  digitalWrite(greenLED, LOW);

  tone(buzzer, 1000, 500);
  delay(700);

  digitalWrite(redLED, LOW);
}

void showScreen() {
  lcd.clear();
  lcd.setCursor(0, 0);
  lcd.print("SMART DOOR LOCK");
  lcd.setCursor(0, 1);
  lcd.print("Enter Password:");
}
