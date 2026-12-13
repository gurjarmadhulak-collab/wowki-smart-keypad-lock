# wowki-smart-keypad-lock
this is create by madhulak
and update some think like 5 sec to 10 sec and 3 attemps
#include <Keypad.h>
#include <LiquidCrystal_I2C.h>

// LCD setup
LiquidCrystal_I2C lcd(0x27, 16, 2);

// Keypad setup
const byte ROWS = 4;
const byte COLS = 4;

char keys[ROWS][COLS] = {
  {'1','2','3','A'},
  {'4','5','6','B'},
  {'7','8','9','C'},
  {'*','0','#','D'}
};

byte rowPins[ROWS] = {9, 8, 7, 6};
byte colPins[COLS] = {5, 4, 3, 2};

Keypad keypad = Keypad(
  makeKeymap(keys), rowPins, colPins, ROWS, COLS
);

// Password
String correctPIN = "1234";
String enteredPIN = "";

// Four states
enum LockState {
  LOCKED,
  ENTERING,
  UNLOCKED,
  LOCKOUT
};

LockState currentState = LOCKED;

// Timers
unsigned long stateStart = 0;
const unsigned long UNLOCK_TIME = 10000;
const unsigned long LOCKOUT_TIME = 30000;

// Attempts
int wrongAttempts = 0;
const int MAX_ATTEMPTS = 3;

// LED pins
const int greenLED = 10;
const int redLED = 11;

void setup() {
  pinMode(greenLED, OUTPUT);
  pinMode(redLED, OUTPUT);

  lcd.init();
  lcd.backlight();

  showLocked();
}

void loop() {
  char key = keypad.getKey();

  switch (currentState) {

    case LOCKED:
      if (key) {
        currentState = ENTERING;
        enteredPIN = "";
        lcd.clear();
        lcd.print("Enter PIN:");
        lcd.setCursor(0, 1);
        lcd.print("PIN: ");
        processKey(key);
      }
      break;

    case ENTERING:
      if (key) {
        processKey(key);
      }
      break;

    case UNLOCKED:
      if (millis() - stateStart >= UNLOCK_TIME) {
        currentState = LOCKED;
        showLocked();
      }
      break;

    case LOCKOUT:
      if (millis() - stateStart >= LOCKOUT_TIME) {
        wrongAttempts = 0;
        currentState = LOCKED;
        showLocked();
      }
      break;
  }
}

void processKey(char key) {

  if (key == '*') {
    enteredPIN = "";
    lcd.setCursor(0, 1);
    lcd.print("PIN:             ");
    lcd.setCursor(5, 1);
    return;
  }

  if (key == '#') {
    checkPIN();
    return;
  }

  if (enteredPIN.length() < 4) {
    enteredPIN += key;
    lcd.print("*");
  }
}

void checkPIN() {

  if (enteredPIN == correctPIN) {

    wrongAttempts = 0;
    currentState = UNLOCKED;
    stateStart = millis();

    digitalWrite(greenLED, HIGH);
    digitalWrite(redLED, LOW);

    lcd.clear();
    lcd.print("Access Granted");
    lcd.setCursor(0, 1);
    lcd.print("Unlocked 10 sec");

  } else {

    wrongAttempts++;

    lcd.clear();
    lcd.print("Wrong PIN!");
    lcd.setCursor(0, 1);
    lcd.print("Attempts: ");
    lcd.print(wrongAttempts);

    enteredPIN = "";

    if (wrongAttempts >= MAX_ATTEMPTS) {
      currentState = LOCKOUT;
      stateStart = millis();

      digitalWrite(redLED, HIGH);
      digitalWrite(greenLED, LOW);

      lcd.clear();
      lcd.print("LOCKOUT!");
      lcd.setCursor(0, 1);
      lcd.print("Wait 30 seconds");
    } else {
      delay(1000);
      currentState = LOCKED;
      showLocked();
    }
  }
}

void showLocked() {
  digitalWrite(greenLED, LOW);
  digitalWrite(redLED, LOW);

  enteredPIN = "";

  lcd.clear();
  lcd.print("DOOR LOCKED");
  lcd.setCursor(0, 1);
  lcd.print("Enter PIN");
}
