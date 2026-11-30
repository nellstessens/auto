#  zelfrijdende auto
In dit project gaan we een zelfrijdende auto bouwen. Dit gaat gebeuren door Nell Stessens (scrum master), Lotte De Bont en Jill Slegers.

De aansluiting tussen Aarduino Uno en de auto zijn:
- L298N -	Arduino Uno	
- ENA -	D5 (PWM)
- IN1 -	D8	
- IN2 -	D9	
- ENB -	D6 (PWM)	
- IN3 -	D10	
- IN4 -	D11	
- GND -	GND
- 5V - 5V

code: 
int ENA = 5;
int IN1 = 8;
int IN2 = 9;

int ENB = 6;
int IN3 = 10;
int IN4 = 11;

void setup() {
  pinMode(ENA, OUTPUT);
  pinMode(ENB, OUTPUT);
  pinMode(IN1, OUTPUT);
  pinMode(IN2, OUTPUT);
  pinMode(IN3, OUTPUT);
  pinMode(IN4, OUTPUT);
}

void loop() {

  // VOORUIT
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);

  analogWrite(ENA, 200);
  analogWrite(ENB, 200);

  delay(2000);

  // NAAR LINKS DRAAIEN
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, HIGH);
  digitalWrite(IN4, LOW);

  delay(2000);

  // ACHTERUIT
  digitalWrite(IN1, LOW);
  digitalWrite(IN2, HIGH);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);

  delay(2000);

  // NAAR RECHTS DRAAIEN
  digitalWrite(IN1, HIGH);
  digitalWrite(IN2, LOW);
  digitalWrite(IN3, LOW);
  digitalWrite(IN4, HIGH);

  delay(2000);
}

Aansluiten van de H-brug:
(Als je het kleine wieltje van je weghoudt)

-RECHTSE WIEL-
Sluit de draad van de plus-pool van het rechtse wiel aan aan OUT 3 van de H-brug (L298N).
Sluit de draad van de min-pool van  het rechtse wiel aan aan OUT 4 van de H-brug (L298N).

-LINKSE WIEL-
Sluit de draad van de plus-pool van het linkse wiel aan aan OUT 2 van de H-brug (L298N).
Sluit de draad van de min-pool van het linkse wiel aan aan OUT 1 van de H-brug (L298N).
