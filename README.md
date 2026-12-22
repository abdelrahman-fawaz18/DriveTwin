# DriveTwin

DriveTwin is a digital twin for electric vehicles. It combines incoming vehicle telemetry with road geometry, elevation and planned stops to forecast battery charge along a route. If the battery would fall below reserve, DriveTwin compares charging options and tracks the selected stop through energy transfer and departure.

The case study follows an electric bus on Montréal streets. SUMO simulates the vehicle and its battery on roads mapped by OpenStreetMap. The dashboard lets an operator approve a charging stop or continue and compare the two recorded outcomes.

**[Try demo](https://abdelrahman-elsayed.com/demos/drivetwin/)** · [Interactive case study](https://abdelrahman-elsayed.com/work/drivetwin/) · [Dashboard walkthrough](docs/engineering/dashboard-walkthrough.md) · [Documentation](docs/README.md)

[![DriveTwin dashboard at 90 seconds with the bus approaching its charger, vehicle readings, a route map and a battery forecast.](docs/media/dashboard/overview.png)](https://abdelrahman-elsayed.com/demos/drivetwin/)

[Charging decision](#charging-decision-in-montréal) · [Dashboard](#operator-dashboard) · [Architecture](#system-architecture) · [Energy forecast](#route-energy-forecast) · [Reliability](#telemetry-and-command-delivery) · [Local setup](#run-locally)

## Charging decision in Montréal

The bus leaves Gare Centrale for Parc La Fontaine with **11.6% charge**. At the first decision, the forecast puts the battery below its **10% reserve** before the end of the trip. The operator can approve a stop at bay 2 with a **12% departure target** or continue without charging.

The closest bay is occupied. DriveTwin compares the drive, wait, charging time and remaining route for each feasible stop. Driving farther to bay 2 gets the bus to its destination earlier than waiting at bay 1. Continuing without a stop saves three minutes but takes the battery below reserve at **6:14**.

![Recorded state of charge for both trips. Charging began at 2:43.2 and ended at 4:23.6. Without the stop the battery crossed below the 10% reserve at 6:14.](docs/engineering/figures/montreal-outcomes.svg)

| Battery and travel time | Charge at bay 2 | Continue without charging |
|:---|---:|---:|
| Forecast minimum | 10.45% | 9.33% |
| Observed minimum | **10.72%** | **9.60%** |
| Arrival charge | 10.74% | 9.62% |
| Energy added | 4.192 kWh | 0 kWh |
| Trip duration (min:sec) | 11:36 | 8:36 |

Both recordings share the first 30 seconds. The chart uses one-second samples. The table uses the minimum charge from each full-resolution trip summary. [Trip recordings and event times](docs/verification/browser-demo.md#montréal-trip-comparison)

## Operator dashboard

The bus was still moving when the operator approved the stop. The Charging Advisor records when the vehicle reached the bay and started drawing power. The battery history shows the effect of that transfer. Select either screenshot to enlarge it.

| Charging Advisor · 4:52 | History · 5:30 |
|:---|:---|
| [![Charging Advisor showing bay 2, energy delivered and departure.](https://abdelrahman-elsayed.com/images/drivetwin/dashboard/charging.png)](https://abdelrahman-elsayed.com/images/drivetwin/dashboard/charging.png) | [![Measured state of charge rising at the charging bay and falling after departure.](https://abdelrahman-elsayed.com/images/drivetwin/dashboard/history.png)](https://abdelrahman-elsayed.com/images/drivetwin/dashboard/history.png) |
| SUMO accepted the stop at 0:39. Battery transfer began at 2:43.2. | The trace rises to 12% over 100.4 seconds of charging. The bus resumes driving at 4:23.8. |

[Follow all six dashboard views](docs/engineering/dashboard-walkthrough.md) · [Inspect the map](docs/engineering/dashboard-walkthrough.md#map) · [Battery measurements](docs/engineering/dashboard-walkthrough.md#measurements) · [Updated forecast](docs/engineering/dashboard-walkthrough.md#energy-forecast)

## System architecture

The vehicle adapter reads 20 signals from **SUMO** through **TraCI**, including speed, battery current, charge and motor temperature. The **React** dashboard uses the vehicle’s position to show its progress on the route. A **Python** service combines the latest stored readings with the road ahead to forecast energy demand.

![SUMO sends observations through SQLite, MQTT and ingestion to PostgreSQL. A storage receipt returns to the vehicle. The forecast and charging advisor inform an operator decision, which the command service checks before the adapter can apply it.](docs/engineering/figures/drivetwin-services.svg)

**Telemetry.** Each packet enters a SQLite queue on the vehicle. Ingestion commits the observation, signal history, current state and receipt together in PostgreSQL. The vehicle removes its copy only after a matching receipt comes back.

**Charging control.** The advisor compares reachable bays, expected waits, target charge and the remaining drive. The command service rechecks the route, bay, vehicle state and expiration of the approved offer. The adapter then checks the lane, braking distance and passenger stops before applying the change.

[Service topology](docs/engineering/runtime-topology.md) · [Storage diagrams](docs/engineering/diagrams.md) · [Dashboard and replay](docs/setup/dashboard.md)

## Route energy forecast

The model starts at the EV’s measured position and speed. Road geometry, elevation, speed limits and planned stops constrain the remaining drive. The planner works backward from each restriction to find where braking must begin, then forward to determine the speed the vehicle can reach.

At intervals of up to 0.2 seconds, the model calculates the work required at the wheels. The change in kinetic energy accounts for acceleration and braking. The change in gravitational potential energy accounts for hills. Rolling resistance and air drag add to the demand.

During braking, recovered energy supplies onboard equipment first. The battery can accept the rest up to its charging power and capacity limits. On the initial 3.51 km Montréal route without a charging stop, the model predicts **10.304 kWh** of battery draw and **2.452 kWh** of recovery. That leaves **7.852 kWh** of net demand.

[Wheel and battery equations](docs/engineering/engineering-walkthrough.md#vehicle-motion-and-battery-energy) · [Numerical implementation](src/evdt/energy/route_aware/ledger.py#L83-L375)

### Reserve along the route

A descent can bring the battery back above reserve after an earlier dip. In a separate Mount Royal forecast, checking arrival alone would have missed the need for a stop.

| Starting charge | Minimum | Arrival | Advice |
|---:|---:|---:|:---|
| 13.6% | 9.78% | 10.21% | Charge |
| 14.0% | 10.18% | 10.61% | Continue |

The geographic regression study compared 70 forecasts with SUMO readings across ten journeys in Montréal, Ottawa and the Vancouver region. The same model coefficients served every route. The largest absolute arrival-charge error was **0.471 percentage points**.

<details>
<summary>Compare all ten routes and the recent-consumption baseline</summary>

![Largest arrival-charge error per journey, with seven forecasts per journey. The largest occurred on the 58.98 km regional trip to Burnaby Mountain.](docs/engineering/figures/geographic-results.svg)

The recent-consumption baseline extrapolates the last 30 seconds of energy use per meter. Stops can inflate this estimate. At the 49 checkpoints where both methods returned predictions, the mean absolute energy error was 0.391 kWh for the route model and 16.853 kWh for the baseline. The route model had the larger error at two checkpoints.

[Route distances, stop counts and evaluation conditions](docs/verification/energy-geographic.md#ten-journey-accuracy-result)

</details>

[Forecast equations](docs/models/route-aware-energy.md) · [Charging logic](docs/engineering/moving-bus-charging.md) · [Mount Royal comparison](docs/verification/moving-bus-charging.md#mount-royal-connected-rehearsal) · [Geographic results](docs/verification/energy-geographic.md)

## Telemetry and command delivery

A vehicle can lose its connection while the battery is charging. The dashboard needs the latest reading when the link returns, and the charging history still needs the samples from the gap.

![A packet stays in the vehicle queue while the connection is down. The vehicle resends it and removes it only when the server confirms the database commit.](docs/engineering/figures/telemetry-recovery.svg)

During a [five-minute outage test](docs/engineering/engineering-walkthrough.md#durable-delivery-through-an-outage), the vehicle kept recording. Its queue emptied **19.84 seconds** after service restoration began, while new readings were still arriving.

**Retrying a reading.** If the server stored a packet but its receipt was lost, the vehicle can resend the original bytes. The server recognizes the event and returns the stored receipt. A late reading fills its original place in history without overwriting a newer dashboard value.

**Retrying a command.** Reissuing a stop could change the route twice. The command service records a single authorization before handing the stop to the adapter. If the response goes missing, that same stop cannot receive a second authorization. Subsequent battery and motion readings show what happened on the road.

## Implementation and verification

| Implementation | Source | Evidence |
|---|---|---|
| Packet storage | [Store](src/evdt/monitoring/repository.py#L88-L211) · [Receipt](src/evdt/monitoring/spool.py#L214-L247) | [Outage](docs/verification/outage-delivery-compatibility.json) |
| Charging recommendation | [Bay and target search](src/evdt/energy/moving_charge_search.py#L35-L162) | [Bay comparison](docs/verification/moving-bus-charging.md#connected-montréal-case) |
| Forecast inputs | [Build](src/evdt/energy/route_aware/admission.py#L183-L249) · [Save](src/evdt/monitoring/route_energy_views.py#L207-L282) | [Study](docs/verification/energy-geographic.md) |
| Command authority | [Grant](src/evdt/moving_charge_journal.py#L148-L169) | [Connected run](docs/verification/moving-bus-charging.md#connected-montréal-case) |
| Energy and motion | [Observe](src/evdt/monitoring/moving_charge_executor.py#L476-L521) | [Trip events](docs/verification/browser-demo.md#montréal-trip-comparison) |

[Engineering walkthrough](docs/engineering/engineering-walkthrough.md) · [Verification by capability](docs/release/capabilities.md)

## Run locally

- **Recorded trip in the browser.** [Open the demo](https://abdelrahman-elsayed.com/demos/drivetwin/) to review the route, choose a charging outcome and inspect the recorded signals. No installation is required.
- **Local monitoring and replay.** Follow the [environment setup](docs/setup/windows-wsl.md) and [prepare the simulation images](docs/release/demo.md#prepare-the-local-images). The local dashboard shows readings from a running SUMO bus and lets you replay the saved trip.
- **Geographic launcher.** Install the [separate scenario bundle](simulation/geographic/README.md) and open [DriveTwin.cmd](DriveTwin.cmd). Select a supported route, services and initial charge in the [launcher](docs/setup/launch-app.md#trip-and-service-selection).

[Source preparation](docs/release/source-package.md) · [New routes](docs/setup/geographic-energy.md) · [Engineering checks](docs/setup/engineering-checks.md)

## Technologies used

| Area | Tools |
|---|---|
| Backend and forecasting | ![Python, FastAPI](docs/media/stack/backend.svg) |
| Dashboard and maps | ![React, TypeScript, Leaflet](docs/media/stack/dashboard.svg) |
| Storage and messaging | ![PostgreSQL, SQLite, MQTT](docs/media/stack/telemetry.svg) via Mosquitto |
| Vehicle integration | ![SUMO](docs/media/stack/sumo.svg) with TraCI |
| Packaging and testing | ![Docker, pytest, Playwright](docs/media/stack/tooling.svg) |

[Full toolchain and dependencies](docs/engineering/toolkit.md)

## License and data

Original code and documentation use the [MIT license](LICENSE). OpenStreetMap inputs retain ODbL 1.0 attribution, and elevation inputs retain their source terms. [Data sources](docs/data-sources.md) · [Third-party notices](docs/rights/README.md)
