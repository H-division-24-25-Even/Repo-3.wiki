6.4
 Motor Sizing Force Calculation (Based on Newton's Second Law)

| Parameter                  | Value          | Unit        | Remarks                                   |
|---------------------------|----------------|-------------|-------------------------------------------|
| Mass (m)                  | 2.5            | kg          | Load to be lifted                         |
| Acceleration due to gravity (g) | 9.8       | m/s²        | Standard gravity                          |
| Force (F = m × g)         | 2.5 × 9.8 = 24.5 | N          | Force required to lift the load           |
| Radius of stud rod (r)    | 6              | mm          |                                           |
|                           | 0.006          | m           | Converted to meters                       |
| Torque (T = F × r)        | 24.5 × 0.006 = 0.147 | Nm     | Torque required to lift the load          |
| Torque in kg-cm           | 0.147 × 9.8 = 1.44 | kg-cm     | Approximate value                         |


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