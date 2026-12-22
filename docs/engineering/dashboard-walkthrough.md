# Following a charging stop in DriveTwin

In the Montréal demonstration, the vehicle accepts a charging stop at 0:39. The battery starts receiving energy more than two minutes later. The dashboard shows what happened between those events and whether the vehicle can finish its route above reserve.

The [Montréal demo](https://abdelrahman-elsayed.com/demos/drivetwin/) follows an electric bus from Gare Centrale to Parc La Fontaine. At **0:30**, choose **Approve charging stop**. The screenshots below follow that recording in trip order. Select any image to see the full dashboard.

[Measurements](#measurements) · [Charging Advisor](#charging-advisor) · [History](#history) · [Overview](#overview) · [Map](#map) · [Energy Forecast](#energy-forecast)

## Measurements

**3:46 · Battery power during the stop**

Choose **Battery** under **Measurement group** to isolate six of the vehicle’s 20 signals. At this instant the pack voltage is 650 V and the current is about −231 A. Their product gives approximately **−150 kW**. The negative sign is the pack’s convention for power flowing into the battery.

[![Battery signals at 226 seconds, including current, energy, power, state of charge, temperature and voltage.](https://abdelrahman-elsayed.com/images/drivetwin/dashboard/measurements.png)](https://abdelrahman-elsayed.com/images/drivetwin/dashboard/measurements.png)

Power describes what is happening at one instant. The charging record accumulates energy over the stop, so it can show how much actually reached the battery.

## Charging Advisor

**4:52 · Execution of the approved stop**

The operator approved bay 2 at 0:37. Two seconds later, the simulator accepted the stop. The bus still had to drive to the bay. Battery transfer began at **2:43.2**, continued until the pack reached **12%** at **4:23.6**, and delivered **4.19 kWh**. Movement resumed at **4:23.8**.

[![Charging Advisor after departure from bay 2, with the energy delivered and the five recorded events from approval to motion.](https://abdelrahman-elsayed.com/images/drivetwin/dashboard/charging.png)](https://abdelrahman-elsayed.com/images/drivetwin/dashboard/charging.png)

The [command journal](../../src/evdt/moving_charge_journal.py#L148-L169) records permission to issue the stop once. The [vehicle observer](../../src/evdt/monitoring/moving_charge_executor.py#L476-L521) checks later readings for energy transfer and movement. This separation lets the operator distinguish a scheduled stop from a completed one.

## History

**5:30 · Battery charge before, during and after the stop**

In **History**, select **Energy and motion** and apply the query from the start of the trip. The trace slopes downward on approach, turns upward at the start of charging and falls again as the vehicle continues. The peak lines up with the advisor’s departure target.

[![State of charge over the first 330 seconds, with a rise from about 10.72% to 12% during charging.](https://abdelrahman-elsayed.com/images/drivetwin/dashboard/history.png)](https://abdelrahman-elsayed.com/images/drivetwin/dashboard/history.png)

The battery received energy for **100.4 seconds**. The trip took three minutes longer than the route without charging. That difference includes the approach, stop and return to traffic. The [two trip histories](../verification/browser-demo.md#montréal-trip-comparison) show where the trajectories separate.

## Overview

**6:05 · Vehicle state after departure**

The bus is traveling at **18 km/h**. Its battery holds **41.06 kWh**, or **11.73%** of nominal capacity. The panel beside the map puts this reading in context. The latest forecast expects a low of **10.46%** before arrival, leaving a margin of **0.46 percentage points** above reserve.

[![Overview with measured charge, speed, stored energy, motor temperature, position and forecast minimum after charging.](https://abdelrahman-elsayed.com/images/drivetwin/dashboard/overview.png)](https://abdelrahman-elsayed.com/images/drivetwin/dashboard/overview.png)

## Map

**7:48 · Recorded position and remaining route**

The recorded path follows the positions received so far. The planned route continues toward Parc La Fontaine. With the charging bays behind the vehicle, the remaining stops and destination explain which part of the route the next forecast needs to cover.

[![Route through Montréal with the observed trajectory, remaining route, passenger stops, charging bays and current position.](https://abdelrahman-elsayed.com/images/drivetwin/dashboard/map.png)](https://abdelrahman-elsayed.com/images/drivetwin/dashboard/map.png)

The map and forecast use the same route assignment. When that assignment changes, a forecast for the previous route can remain in history, but the service must check the current assignment before presenting guidance. [Forecast input checks](engineering-walkthrough.md#forecast-input-provenance)

## Energy Forecast

**9:10 · Remaining demand after charging**

The latest forecast on screen uses the reading at **8:45**. Over the remaining 1.39 km, it estimates 3.18 kWh of battery draw and 0.71 kWh returned by braking. Subtracting recovered energy leaves **2.47 kWh** of net demand.

[![Energy Forecast showing 11.31% at the forecast cutoff, 10.58% minimum charge, 10.60% predicted at arrival and 2.47 kWh net energy needed.](https://abdelrahman-elsayed.com/images/drivetwin/dashboard/forecast.png)](https://abdelrahman-elsayed.com/images/drivetwin/dashboard/forecast.png)

The predicted charge reaches its lowest point **before** arrival. A downhill segment can return energy to the pack, so the charging advisor checks the minimum across the route. Here the predicted minimum of **10.58%** clears the 10% reserve. The bus arrived at **11:36** with **10.74%** charge.

[Route model and assumptions](../models/route-aware-energy.md#work-and-battery-accounting) · [Charging policy](moving-bus-charging.md) · [Compare the two recorded decisions](../verification/browser-demo.md#montréal-trip-comparison) · [Interactive dashboard gallery](https://abdelrahman-elsayed.com/work/drivetwin/#dashboard)

Map data © [OpenStreetMap contributors](https://www.openstreetmap.org/copyright). The [data sources](../data-sources.md) and [third-party notices](../rights/README.md) cover the recorded demonstration.
