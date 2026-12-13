Final Week – Testing and Verification

Smart Keypad Door Lock – Test Checklist
https://drive.google.com/file/d/1TNZVfc6LiBt2cY5CWalE68gx4DexjtgY/view?usp=drivesdk
my projrct video link
No.| Test Scenario| Input / Action| Expected Result| Result
1| Correct PIN| Enter 1234 + #| Door unlocks| Pending
2| Wrong PIN| Enter 1111 + #| Access denied| Pending
3| PIN masking| Enter four digits| LCD displays ****| Pending
4| Auto-lock| Wait 10 seconds after unlocking| Door locks automatically| Pending
5| Wrong attempt counter| Enter wrong PIN 3 times| Lockout activates| Pending
6| Lockout timer| Wait 30 seconds| System returns to locked state| Pending
7| Old PIN verification| Press A and enter correct old PIN| New PIN entry starts| Pending
8| Incorrect old PIN| Enter incorrect old PIN| PIN change rejected| Pending
9| New PIN confirmation| Enter and confirm matching new PIN| PIN changes successfully| Pending
10| EEPROM persistence| Restart simulation and enter new PIN| Previously saved PIN works| Pending

Important: Change each Pending result to PASS or FAIL only after actually running that test.

Testing Summary

Total Test Cases: 10

Passed: To be updated after testing

Failed: To be updated after testing

Demo Video

Project demonstration video: [PASTE YOUR VIDEO LINK HERE]

The demonstration should show:

- Keypad PIN entry
- PIN masking on LCD
- Servo unlocking and automatic locking
- Incorrect PIN and lockout
- PIN change process
- EEPROM persistence after restart

Final Verification

All test scenarios must be executed in the Wokwi simulator or on the physical prototype. Results must reflect actual testing.
Week 3 – EEPROM Storage and PIN Change

New Features

- EEPROM-based PIN storage.
- PIN remains saved after a power cycle (when EEPROM persistence is enabled).
- Change PIN using the keypad.
- Old PIN verification before changing.
- New PIN confirmation.
- LCD feedback for successful and unsuccessful PIN changes.

PIN Change Process

1. Press A while the door is locked.
2. Enter the existing PIN.
3. Enter a new four-digit PIN.
4. Confirm the new PIN.
5. The new PIN is saved in EEPROM.

Security and Access Control

- Three consecutive incorrect PIN attempts trigger LOCKOUT.
- LOCKOUT lasts 30 seconds.
- Correct PIN unlocks the simulated door for 10 seconds.
- PIN digits are masked on the LCD.

Testing

Tested features:

- Correct and incorrect PIN entry.
- Automatic relocking.
- Three-attempt lockout.
- PIN change and confirmation.
- EEPROM save and reload after restart.

Hardware and Software

- Arduino Uno
- 4×4 Keypad
- 16×2 I2C LCD
- Servo motor
- Green and red LEDs
- EEPROM library
- Keypad library
- LiquidCrystal_I2C library
- Servo library
#include <Keypad.h>
#include <LiquidCrystal_I2C.h>
#include <Servo.h>
#include <EEPROM.h>
#include <string.h>

// ================= LCD =================
LiquidCrystal_I2C lcd(0x27, 16, 2);

// ================= SERVO =================
Servo doorServo;
const int SERVO_PIN = 12;
const int GREEN_LED = 10;
const int RED_LED = 11;

// ================= KEYPAD =================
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
  makeKeymap(keys),
  rowPins,
  colPins,
  ROWS,
  COLS
);

// ================= EEPROM =================
#define PIN_ADDRESS 0
#define MARKER_ADDRESS 10
#define EEPROM_MARKER 165

char correctPIN[5] = "1234";
char enteredPIN[5] = "";
char newPIN[5] = "";
char confirmPIN[5] = "";

int pinLength = 0;

// ================= STATES =================
enum LockState {
  LOCKED,
  ENTERING,
  UNLOCKED,
  LOCKOUT,
  CHANGE_OLD_PIN,
  CHANGE_NEW_PIN,
  CONFIRM_NEW_PIN
};

LockState currentState = LOCKED;

// ================= TIMERS =================
unsigned long stateStart = 0;
unsigned long messageStart = 0;

const unsigned long UNLOCK_TIME = 10000;
const unsigned long LOCKOUT_TIME = 30000;
const unsigned long MESSAGE_TIME = 1200;

// ================= ATTEMPTS =================
int wrongAttempts = 0;
const int MAX_ATTEMPTS = 3;

bool showingMessage = false;

// ================= EEPROM FUNCTIONS =================

void savePIN(const char* pin) {

  for (int i = 0; i < 4; i++) {
    EEPROM.update(PIN_ADDRESS + i, pin[i]);
  }

  EEPROM.update(MARKER_ADDRESS, EEPROM_MARKER);

  strcpy(correctPIN, pin);
}

void loadPIN() {

  if (EEPROM.read(MARKER_ADDRESS) == EEPROM_MARKER) {

    bool valid = true;

    for (int i = 0; i < 4; i++) {
      char digit = EEPROM.read(PIN_ADDRESS + i);

      if (digit < '0' || digit > '9') {
        valid = false;
        break;
      }

      correctPIN[i] = digit;
    }

    if (valid) {
      correctPIN[4] = '\0';
      return;
    }
  }

  // First startup or invalid EEPROM data
  savePIN("1234");
}

// ================= INPUT FUNCTIONS =================

void clearInput() {
  pinLength = 0;
  enteredPIN[0] = '\0';
}

void addDigit(char key) {

  if (pinLength < 4) {
    enteredPIN[pinLength] = key;
    pinLength++;
    enteredPIN[pinLength] = '\0';

    lcd.print("*");
  }
}

void showPINPrompt(const char* message) {
  clearInput();
  lcd.clear();
  lcd.print(message);
  lcd.setCursor(0, 1);
  lcd.print("PIN: ");
}

// ================= DISPLAY =================

void showLocked() {

  currentState = LOCKED;
  clearInput();

  doorServo.write(0);

  digitalWrite(GREEN_LED, LOW);
  digitalWrite(RED_LED, LOW);

  lcd.clear();
  lcd.print("DOOR LOCKED");
  lcd.setCursor(0, 1);
  lcd.print("PIN / A=Change");
}

void showMessage(const char* line1, const char* line2) {

  lcd.clear();
  lcd.print(line1);
  lcd.setCursor(0, 1);
  lcd.print(line2);

  messageStart = millis();
  showingMessage = true;
}

// ================= WRONG PIN =================

void wrongPassword() {

  wrongAttempts++;

  clearInput();

  if (wrongAttempts >= MAX_ATTEMPTS) {

    currentState = LOCKOUT;
    stateStart = millis();

    digitalWrite(RED_LED, HIGH);
    digitalWrite(GREEN_LED, LOW);

    lcd.clear();
    lcd.print("LOCKOUT!");
    lcd.setCursor(0, 1);
    lcd.print("Wait 30 seconds");

  } else {

    currentState = LOCKED;

    showMessage("Wrong PIN!", "Try again");
  }
}

// ================= UNLOCK DOOR =================

void unlockDoor() {

  wrongAttempts = 0;

  currentState = UNLOCKED;
  stateStart = millis();

  clearInput();

  doorServo.write(90);

  digitalWrite(GREEN_LED, HIGH);
  digitalWrite(RED_LED, LOW);

  lcd.clear();
  lcd.print("Access Granted");
  lcd.setCursor(0, 1);
  lcd.print("Unlocked 10 sec");
}

// ================= PIN CHANGE =================

void startPINChange() {

  currentState = CHANGE_OLD_PIN;

  showPINPrompt("Enter Old PIN");
}

void verifyOldPIN() {

  if (strcmp(enteredPIN, correctPIN) == 0) {

    wrongAttempts = 0;

    currentState = CHANGE_NEW_PIN;

    showPINPrompt("Enter New PIN");

  } else {

    wrongPassword();
  }
}

void acceptNewPIN() {

  strcpy(newPIN, enteredPIN);

  currentState = CONFIRM_NEW_PIN;

  showPINPrompt("Confirm New PIN");
}

void confirmNewPIN() {

  if (strcmp(enteredPIN, newPIN) == 0) {

    savePIN(newPIN);

    wrongAttempts = 0;

    currentState = LOCKED;

    showMessage("PIN Changed!", "Saved in EEPROM");

  } else {

    currentState = CHANGE_NEW_PIN;

    showMessage("PIN Mismatch!", "Enter New PIN");

  }
}

// ================= KEY HANDLER =================

void handleKey(char key) {

  if (key == 'B') {

    if (currentState == CHANGE_OLD_PIN ||
        currentState == CHANGE_NEW_PIN ||
        currentState == CONFIRM_NEW_PIN) {

      showLocked();
      return;
    }
  }

  if (key == '*') {

    clearInput();

    lcd.setCursor(0, 1);
    lcd.print("PIN:            ");
    lcd.setCursor(5, 1);

    return;
  }

  if (key == '#') {

    if (pinLength != 4) {
      showMessage("Enter 4 Digits", "Try Again");
      return;
    }

    switch (currentState) {

      case ENTERING:
        if (strcmp(enteredPIN, correctPIN) == 0) {
          unlockDoor();
        } else {
          wrongPassword();
        }
        break;

      case CHANGE_OLD_PIN:
        verifyOldPIN();
        break;

      case CHANGE_NEW_PIN:
        acceptNewPIN();
        break;

      case CONFIRM_NEW_PIN:
        confirmNewPIN();
        break;

      default:
        break;
    }

    return;
  }

  if (key >= '0' && key <= '9') {
    addDigit(key);
  }
}

// ================= SETUP =================

void setup() {

  pinMode(GREEN_LED, OUTPUT);
  pinMode(RED_LED, OUTPUT);

  doorServo.attach(SERVO_PIN);

  lcd.init();
  lcd.backlight();

  loadPIN();

  showLocked();
}

// ================= MAIN LOOP =================

void loop() {

  // Non-blocking message timer
  if (showingMessage) {

    if (millis() - messageStart >= MESSAGE_TIME) {
      showingMessage = false;
      showLocked();
    }

    return;
  }

  // Read keypad
  char key = keypad.getKey();

  // LOCKOUT state
  if (currentState == LOCKOUT) {

    if (millis() - stateStart >= LOCKOUT_TIME) {

      wrongAttempts = 0;

      showLocked();
    }

    return;
  }

  // UNLOCKED state
  if (currentState == UNLOCKED) {

    if (millis() - stateStart >= UNLOCK_TIME) {
      showLocked();
    }

    return;
  }

  // LOCKED state
  if (currentState == LOCKED) {

    if (key == 'A') {
      startPINChange();
      return;
    }

    if (key >= '0' && key <= '9') {

      currentState = ENTERING;

      showPINPrompt("Enter PIN");

      addDigit(key);
    }

    return;
  }

  // Other PIN entry states
  if (currentState == ENTERING ||
      currentState == CHANGE_OLD_PIN ||
      currentState == CHANGE_NEW_PIN ||
      currentState == CONFIRM_NEW_PIN) {

    if (key) {
      handleKey(key);
    }
  }
}
