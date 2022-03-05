# MOTOR AND BATTERY SIZING :-
## 1.) MOTOR SIZING :-
We will be using only one DC motor.

REQUIRED FORMULAE :-
T = M x A x D /2
where,

T= Torque

M= Mass

A= Acceleration

D= Diameter

REQUIRED INFORMATION :-
|RATED RPM AT 12 V|RATED TORQUE IN Kg - Cm AT 12 V|
|-----------------|-------------------------------|
|1000|0.12|
|500|0.25|
|300|0.35|
|200|0.5|
|150|0.8|
|100|1.2|
|60|2|
|30|4|
|15|8|
|10|12|
|3.5|30|


|MATERIAL 1|MATERIAL 2|COEFFECIENT OF FRICTION|
|----------|----------|-----------------------|
|Aluminum|Aluminum|1.05|
|Aluminum|Steel|0.45|
|Glass|Glass|0.9|
|Glass|Metal|0.6|
|Leather|Metal|0.4|
|Leather|Wood|0.4|
|Nylon|Nylon|0.25|
|Acrylic|Acrylic|0.6|
|Rubber|Rubber|1.16|
|Rubber|Wood|0.5|
|Skin|Metals|0.9|
|Wood|Wood|0.3|
|Wood|Metal|0.4|


CALCULATIONS :-
F = µmg

hence, by Observing the table we can see that the coefficient of friction = 0.4

F = 292.9N

Torque = FD/2

Diameter = 30cm

Torque = 6.6kg-cm

Safety factor (FOS) = 1.5

Final Torque = 10Nm

## 2.) ADAPTER SIZING :-
WE NEED ADAPTOR FOR   -- MAJOR PARTS :-

ADAPTOR SIZING TABLE :-
|SL NO.|COMPONENTS|QUANTITY|VOLTAGE|CURRENT|CURRENT X 1.2|
|------|----------|--------|-------|-------|-------------|
1|Arduino|1|5V|50mA|60mA|
2|DC Motor|2|12V|300mA|720mA|
3|IR Sensor|1|5V|40mA|48mA|
4|LED|1|2V|20mA|24mA|
### STANDARD ADAPTOR SIZES IN MARKET :-
|ADAPTOR VOLTAGE|CURRENT RATINGS|
|---------------|---------------|
|12V|0.5 A|
|12 V|1 A|
|12 V|2 A|
|5 V|1 A|
|5 V|1.5 A|
|5 V|2 A|
|5 V|2.5 A|
|5 V|3 A|

## TOTAL RATINGS :-
### VOLTAGE RATINGS	CURRENT RATINGS

APPLYING FACTOR OF SAFETY (FOS) :-
FOS = 1.2

### VOLTAGE RATINGS	CURRENT RATINGS
