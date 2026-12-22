# DriveTwin system overview

DriveTwin uses vehicle telemetry and a physics-based energy model to estimate how much charge an EV will have throughout a trip. If the forecast falls below reserve, the advisor compares the time spent reaching a charging bay, waiting, charging and finishing the route.

In the Montréal case study, an electric bus leaves Gare Centrale with 11.6% charge. Its predicted minimum of 9.33% falls below the 10% reserve, which triggers a search for a charging stop.

![The vehicle sends readings for storage, forecasting and review. The approved stop returns through the command service.](figures/drivetwin-services.svg)

[Follow the vehicle through six dashboard views](dashboard-walkthrough.md) · [Explore the route in the demo](https://abdelrahman-elsayed.com/demos/drivetwin/)

## Vehicle observations

SUMO advances the bus along the route. The vehicle adapter reads 20 signals through TraCI and stores them locally. A sender publishes the readings over MQTT. Ingestion replies after committing the packet to PostgreSQL. The dashboard retrieves the vehicle’s position, state of charge, speed and signal history through the read API.

## Forecast and recommendation

The route model starts with the latest accepted reading and projects motion along the remaining roads. It accounts for stops, hills, equipment and regenerative braking. If the battery would dip below reserve, the advisor compares compatible bays and departure targets. A farther bay can save time when the closest one has a long wait.

## Charging and observation

At 0:30 in the [recorded trip](https://abdelrahman-elsayed.com/demos/drivetwin/), the operator can approve bay 2 or continue. Both paths reach the destination. The approved stop takes three additional minutes and raises the lowest charge from 9.60% to 10.72%.

The command service checks the approved offer again before handing it to the adapter. A stop acknowledgment establishes the simulator accepted the schedule change. Battery and speed readings establish when transfer began, when the target was reached and when driving resumed.

[Compare the recordings](../verification/browser-demo.md#montréal-trip-comparison) · [Inspect delivery, prediction and command handling](engineering-walkthrough.md) · [Technical walkthrough](technical-walkthrough.md) · [Launcher](../setup/launch-app.md)
