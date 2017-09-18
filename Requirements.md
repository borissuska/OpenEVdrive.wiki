INCOMPLETE - try calucalte according recommended answer to this question https://www.researchgate.net/post/How_can_we_calculate_the_required_torque_to_move_a_massive_object_by_means_of_gear_assembly2



# EV drive requirements

The main requirement is ability to move electric vehicle at speed from 0 to 250 km/h. Acceleration 0-100 km/h should be lower than 10s. Do it really environmental-friendly it have allow electricity recuperation. What exactly does it mean?

## What is electric vehicle for purposes of requirements definition?

EV is up to 3500 kg of mass which is moving on 4 wheels. By the [most popular answer to this question](https://www.researchgate.net/post/How_can_we_calculate_the_required_torque_to_move_a_massive_object_by_means_of_gear_assembly2) the moving vehicle is affected by rolling resistance, forces due to gradient, aerodynamic drag and inertial force (during acceleration). For next calculations we suppose car equiped with 15''-20'' rims which is 607 - 711 mm overall wheel diameter.

### 

Vehicle on move start has to overcome rolling resistance approx. equal to 500 N [[1]] and car moving at 250 km/h speed faces approx. aearodynamic drag of 1800 N [[2]].

## What does the speed from 0 to 250 km/h means?

If common wheel diameter is 600-700 mm, EV drive for 250 km/h speed have to do 1 900 - 2 200 rpm. Over all it's required control rpm between 0 and 2 200.

# Requirements in numbers

TBD



[1]: Rolling resistance has been computed using equation [F={\frac  {Nb}{r}}](https://en.wikipedia.org/wiki/Rolling_resistance), where normal force (gravity) equal to 34 300 N, coefficient of rolling friction equals to 2.4-4.5 mm and radius of common wheel is 300-350 mm.

[2]: Aerodynamic drag has been computed using equation [F_{D}\,=\,{\tfrac  12}\,\rho \,u^{2}\,C_{D}\,A](https://en.wikipedia.org/wiki/Drag_equation). Where mass density coeficient has been used as 1.2922 (air density at 0°C), flow velocity equals to 250 km/h speed but defined as 69.4 m/s and drag coeficient multiplied by car frontal area has been used as median of [example values](https://en.wikipedia.org/wiki/Automotive_aerodynamics) equal to 0.58.