**_"Features, the best part of anything!"_**
> Page is a work in progress
***
# Understanding the UI
![Screenshot (396)](https://github.com/user-attachments/assets/40f5bb0f-2842-4138-8b20-10be25722885)
Here, we have an image of the standard information. Let's go over it in order.
### The Blue Bit
We can see our periapsis and apoapsis to the left and right, semi-major axis, and orbital eccentricity.
***
> Note that this wiki will not be going over definitions of astrophysics terms. For that, I'd recommend [Wikipedia's "Orbital elements" article.](https://en.wikipedia.org/wiki/Orbital_elements)
***

In the middle, we have a rudimentary depiction of an orbit. No use, just for fun :)

### The Yellow Bit
This portion displays more information about the orbit. This includes altitude, orbital velocity, orbital period, time to {apsis}, warp speed, and dV.
* Orbital period means how long it takes to complete an orbit
* Warp speed is how fast time is passing by (ex. Warp speed of 1 means 1 sec/1 sec, 100 means 100 sec/1 sec, etc.)
* dV is an abbreviation for delta-V

## The List of Inputs (The White Bit)
This section displays all potential inputs.
***
> The "save" and "load" functions do not work yet, and likely will not be implemented until version 0.3.0 or later.
***
### Updating the sim
"type 'u' to update the simulation"
Updating the simulation is one of the most important pieces of the program. Without it, the sim would be stuck at the same position forever. Not very fun to stare at.
* Takes how much time has passed and uses that to update the simulation accordingly.

### Time Warp
"type 'warp' to change the speed of time"
Right what it says on the can. Allows the user to change the warp speed. Useful for watching the statistic fluctuate.

### Auto-Update
"type 'auto' to auto-update"
Again, conveniently self-explanatory. Updates the simulation by itself approx. 5x per second.

### Adjusting Your Orbit
"type 'burn' to make a burn at apoapsis or periapsis"
Time for the fun stuff! In this case, the term "burn" references an orbital maneuver.
***
> wait, it's spelled "maneuver" and not "manuever"?
***
Once the user select which apsis to change, you will be warped to the opposite apsis (because physics) and time will stop until the burn is complete. The user then inputs their desired apsis height. A confirmation prompt is then shown displaying the needed dV to complete the burn. If the user confirms, the burn is completed and the ship's dV reserves are updated.

