6.4
MOTOR SIZING
FORCE CALCULATION(as per Newton second law)
F=mg(since the lift is moving in vertical direction)
m=2.5kg
g=9.8m
F=2.5*9.8=24.5N
Torque=F*r where,
F=force acting on the body r=distance
Radius of stud rod
r=6mm=0.006m
Torque=24.5*0.006=0.147Nm
convert to kg-cm:
0.147Nm*9.8=1.44kg-cm(approx)


BATTERY SIZING:
| Sl.No. | Component              | Quantity | Operating Voltage | Operating Current (each) | Total Current |
|--------|------------------------|----------|--------------------|----------------------------|----------------|
| 1      | Arduino Mega 2560      | 1        | 5 V                | 100 mA                     | 100 mA         |
| 2      | HC-05 Bluetooth Module | 1        | 3.3 V              | 50 mA                      | 50 mA          |
| 3      | DC Motor               | 1        | 12 V               | 300 mA                     | 300 mA         |

Total current consumption = 100 + 50  + 300 = 450mA*

Factor of Safety = 1.2

Total with FoS = 450× 1.2 = 540 mA* = 0.54 A


Therefore we require an adapter of 12v,0.54A adapter 