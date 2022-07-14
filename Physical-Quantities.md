## How to use them?

The following example shows how to use physical quantities:

`auto a = 10_cm;`

`auto b = 10_sec;`

`auto c = a / b;`

And that declares 3 variables; A distance, a time, and a velocity. The compiler can tell it's a distance because of the suffix _cm. And the same for the time which is through the suffix _sec. For the velocity, it's simply because it's a distance divided by a time. If you divide it by time again, it'll become an acceleration.

`auto d = c / 1_sec;`

Once these variables are declared, their types never change. If it's a velocity, it'll remain a velocity throughout the entire variable's lifetime. You can change its value as long as you respect its type. So a distance could be incremented by another distance. But you can't add a primitive variable to it because it doesn't have a unit. So you could do this:

`a += 17_inch;`

But can't do this:

`a += 17.0;`

However, you could multiply it or divide it by a primitive type. Such as:

`a *= 1.5;`

Which simply means expand the distance by 50%. Multiplying or dividing a physical quantity (such as Distance, Time, ... etc) by a real number (double, int, ... etc) won't change the type. The primitive real number variable is treated as a ratio or a scaling factor in this case.

In general you can only add variables of the same quantities. You can only add Distances to Distances and Velocities to Velocities and so on. Because physically that is meaningless. But you can multiply and divide different quantities. And the result will be another type all together.

You can print the physical quantities types by either directly with cout:

`cout << "Time is " << b << endl;`

Which results in:
`Time is 10 seconds`

Or you could get that as std::string. Which is through the toString() function:
`b.toString()`

Or you could convert it to a specific unit:

`b.toHours();`

`b.toMilliseconds();`

`a.toFeet();`

`a.toMeters();`

`c.toKilometersPerHour();`

`c.toMetersPerSecond();`

## What are the available types/units?

### Distance, Area, Volume:

Kilometers (_km)

Meters (_m)

Centimeters (_cm)

Millimeters(_mm)

Nanometers(_nm)

Miles (_miles)

Inches (_inch)

Feet (_ft)

### Angle:

Radians (_rad)
Degrees (_deg)

### Time:

Hours (_hours)

Minutes (_minutes)

Seconds (_sec)

Milliseconds (_msec)

Microseconds (_usec)

Nanoseconds (_nsec)

### Velocity:

Kilometers/Hour (_kph)

Miles/Hour (_mph)

Meters/Second (_mps)

### Mass:

Kilograms (_km)

Grams (_g)

Milligrams (_mg)

Micrograms (_ug)

Nanograms (_ng)

Pounds (_lb)

Ounces (_oz)

### Energy:

Gigajoules (_GJ)

Megajoules (_MJ)

Kilojoules (_kJ)

Joules (_J)

Millijoules (_mJ)

Microjoules (_uJ)

Nanojoules (_nJ)

KilowattHours (_kWh)

Calories (_cal)

Kilocalories (_kcal)

### Force:

Newtons (_N)

### Power:

Gigawatts (_GW)

Megawatts (_MW)

Kilowatts (_kW)

Watts (_W)

Milliwatts (_mW)

Microwatts (_uW)
