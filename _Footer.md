 Embodied Energy Summary Table

| Sl. No. | Part Name | Material        | Qty | Est. Unit Weight (kg) | Total Weight (kg) | MJ/kg | Total Embodied Energy (MJ) |
|---------|-----------|------------------|-----|------------------------|--------------------|--------|-----------------------------|
| 1       | Gear      | Acrylic sheet    | 4   | 0.05                   | 0.20               | 110    | 22.00                       |
| 2       | Gear      | Acrylic sheet    | 1   | 0.05                   | 0.05               | 110    | 5.50                        |
| 3       | Gear      | Nuts             | 14  | 0.003                  | 0.042              | 153    | 6.43                        |
| 4       | Gear      | Nuts and Bolts   | 4   | 0.003                  | 0.012              | 153    | 1.84                        |
| 5       | Base      | Acrylic sheet    | 2   | 0.05                   | 0.10               | 110    | 11.00                       |
| 6       | Gear      | L clamp          | 4   | 0.024                  | 0.096              | 153    | 14.69                       |
| 7       | Gear      | Nutbot (Nylon)   | 8   | 0.006                  | 0.048              | 148    | 7.10                        |
| 8       | Gear      | Washer           | 8   | 0.002                  | 0.016              | 153    | 2.45                        |
| 9       | Stand     | Steadrod         | 4   | 0.018                  | 0.072              | 148    | 10.66                       |
| 10      | Stand     | Nuts             | 8   | 0.003                  | 0.024              | 153    | 3.67                        |
| 11      | Stand     | Steadrod         | 2   | 0.018                  | 0.036              | 148    | 5.33                        |
| 12      | Stand     | Nuts             | 4   | 0.003                  | 0.012              | 153    | 1.84                        |
| 13      | Stand     | L clamp          | 2   | 0.024                  | 0.048              | 153    | 7.34                        |
| 14      | Stand     | Nuts and Bolts   | 4   | 0.003                  | 0.012              | 153    | 1.84                        |

|         | *Total* |                  |     |                        |                    |        | *≈ 101.79 MJ*             |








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
|        | DC Motor               | 1        | 12 V               | 300 mA                     | 300 mA         |

Total current consumption = 100 + 50 + 300 = 450 mA

Factor of Safety = 1.2

Total with FoS = 450 × 1.2 = 540 mA = 0.54 A

THEREFORE WE REQUIRE AN ADAPTER OF 12V,0.54A SPECIFICATION