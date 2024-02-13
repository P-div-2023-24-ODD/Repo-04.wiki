<html>
<body>

## MOTOR SIZING OF 1ST MOTOR ##

Torque = F * r (In N-m) (SI UNIT)

where F- Force acting on the body

r- Lever arm length , T- Torque

Volume=V=463.576 x 10^-6 m^3(IN SI UNIT)

m=mass=volume x density

m=0.445 Kg

g= acceleration due to gravity (9.81 m/s^2)

F=mg= 4.3655 N (AS PER NEWTON'S SECOND LAW OF MOTION)

T=Fxr

T=305.58 x 10^-3 Nm

Factor of safety = 1.5

T(net)= Tx1.5

T(net)=45.8 Nm

HENCE WE REQUIRE A STEPPER MOTOR OF 30 RPM





## MOTOR SIZING OF 2ND  MOTOR ##

Torque = F * r (In N-m) (SI UNIT)

where F- Force acting on the body

r- Lever arm length , T- Torque

Volume=V=51.108 x 10^-6 m^3 (IN SI UNIT)

density=0.961 X 10^3

m=mass=volume x density

m=0.0491 Kg

g= acceleration due to gravity (9.81 m/s^2)

F=mg=0.4817 N (AS PER NEWTON'S SECOND LAW OF MOTION)

T=Fxr

T=24.62 X 10^-3 Nm

Factor of safety = 1.5

T(net)= Tx1.5

T(net)= 3.69 Ncm

HENCE WE REQUIRE 2 servo motors of 3000 rpm

</path></svg></a>BATTERY SIZING</h1>


|SL No. | Component | Quantity | Operating voltage | Operating Current of each Component | Total Current|
|-- | -- | -- | -- | -- | --|
|1|DC MOTOR|1|12V|400ma|400ma|
|2|SERVO MOTORS|2|5V|600ma|1200ma|
|3|ARDINO MOTHERBOARD|1|5-12V|-|-|
|4|LED LIGHTS|14|5V|50ma|700ma|
|5|IR SENSOR|2|5V|20ma|20ma|
|6|RESISTORS|12|

Total current consumption = 2320mA

 Factor of safety = 1.2

 Total current consumption(with factor of safety)= 3A

 Therefore we require two adapters of 5V, 2A and 12V, 1A specification.

<!--EndFragment-->
</body>
</html>