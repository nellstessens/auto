#  zelfrijdende auto
In dit project gaan we een zelfrijdende auto bouwen. Dit gaat gebeuren door Nell Stessens (scrum master), Lotte De Bont en Jill Slegers, Ryan Vanpachtenbeke, Vira Shcherbyna.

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



Aansluiten van de H-brug:
(Als je het kleine wieltje van je weghoudt)

-RECHTSE WIEL-
Sluit de draad van de plus-pool van het rechtse wiel aan aan OUT 3 van de H-brug (L298N).
Sluit de draad van de min-pool van  het rechtse wiel aan aan OUT 4 van de H-brug (L298N).

-LINKSE WIEL-
Sluit de draad van de plus-pool van het linkse wiel aan aan OUT 2 van de H-brug (L298N).
Sluit de draad van de min-pool van het linkse wiel aan aan OUT 1 van de H-brug (L298N).
