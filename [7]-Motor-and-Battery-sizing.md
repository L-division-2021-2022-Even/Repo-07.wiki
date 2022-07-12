## For our project, we will be making use of the following materials:

1) Aluminum Rod for the jumping mechanism
2) Acrylic sheets as the base for the frog's legs
3) Plastic bottle caps to help the bot in the process of jumping

## Volume calculation of the equipments
- Rod: 4.98 cubic centimeters

- Acrylic Base: 26.8 cubic centimeters

- Plastic Bottle caps: 26 cubic centimeters
## Mass calculation of the equipments
1) Aluminum Rod (mass):  2.7 * 4.98 = 13.5 gms

2) Acrylic Base (mass):  1.18 * 26.8 = 31.6 gms

3) Plastic Bottle caps (mass): 1.026 * 26.7 gms

4) Motor (while jumping): 50 gms

Total Mass: 101 gms (approx)

### Force calculation

F = (Total mass) * (acceleration due to gravity)
F = 0.1 * 9.81
`F = 0.98 Newtons`

After including the FOS of 1.5, `F = 0.98 Newtons`.

Torque = 0.98 * 1.5 cm = 1.47 kg-cm.

This calculation does not include the force exerted by the rubber band. **While** jumping, the torque needed is less, while the force is increased. But the torque required **for** jumping to initiate is very high, as the motor has to roll down while keeping the grip. So we need a motor which has a dual shaft capability. A [BO-DC](https://www.amazon.in/OLatus-OL-MOTOR-TT-Motor-Arduino-Pieces/dp/B074P5QFYT) motor. 

**Due to the complexity, we have come to a conclusion, after multiple trial and errors to decide that the motor should have an RPM of 60**.

- The motor link is [here](https://www.electronicscomp.com/60-rpm-single-shaft-bo-motor-straight?gclid=CjwKCAjwt7SWBhAnEiwAx8ZLamG67SUiL_e5QZ9eV3tx2A5tCSmG7M0UxRkj1i8pNJyNLE_g9DWh8hoCyG8QAvD_BwE).

The current consumed by this motor is 160 milli Amps. 

To power such a motor, a simple 9V battery might be enough. Although a 9V Li-Po would work better as it has very less internal resistance.

