# Engineering traces from readings to observed charging

DriveTwin uses EV telemetry to forecast battery charge and recommend charging stops. The electric bus case study shows how the system stores observations, builds a forecast and verifies an approved stop. The outage test, recorded trip and independent charging check use separate runs. Working time refers to the simulation clock. Wall time measures elapsed time on the computer.

1. [Durable delivery through an outage](#durable-delivery-through-an-outage)
2. [Forecast input provenance](#forecast-input-provenance)
3. [Vehicle motion and battery energy](#vehicle-motion-and-battery-energy)
4. [Charging approval through observed effect](#charging-approval-through-observed-effect)

```mermaid
flowchart LR
    V[SUMO and Vehicle Adapter] -->|Queued readings| D[Durable delivery]
    D -->|Accepted observations| F[Forecast and charging advice]
    F -->|Provisional stop| O[Operator]
    O -->|Approval| C[Guarded command]
    C -->|Authorized stop| V
    V -->|Observed transfer and motion| D
```

## Durable delivery through an outage

The Vehicle Adapter saves each original observation packet in SQLite before the Sender publishes it over MQTT. Ingestion stores the accepted packet, history, current-state changes, and receipt in one PostgreSQL transaction. Only after that transaction commits does it publish the receipt. A broker acknowledgment alone cannot retire the queued original.

The queue checks the receipt's run, bus, source, event identity, and packet hash before retiring that event. A hash is a fingerprint of the packet's bytes. A rejected observation receives an auditable rejection rather than becoming an accepted reading.

![Queue retry and receipt following a lost connection.](figures/telemetry-recovery.svg)

If the server commits a packet but the receipt gets lost, the sender retries the same bytes. Ingestion recognizes the stored event and returns its existing receipt without duplicating the observation. A delayed packet can fill a gap in the signal history. Its original observation time determines whether it can also update the latest reading.

In the [five-minute delivery test](../verification/outage-delivery-compatibility.json), the broker and ingestion service were stopped together. The database event count stayed flat while the vehicle generated 300 more packets. When recovery began, the queue held 302 packets, including two already pending. The receiver became ready 2.23 seconds into recovery. By 19.84 seconds the queue was empty, even though the vehicle was still generating readings. Comparing the accepted packets against their originals confirmed that replay preserved the contents.

[Storage transaction and duplicate handling](../../src/evdt/monitoring/repository.py#L88-L211) · [Receipt matching](../../src/evdt/monitoring/spool.py#L214-L247)

## Forecast input provenance

Provenance records where an estimate's inputs came from. The trusted input builder binds an accepted observation to its authenticated source, working-time cutoff, route context, and approved assignment. Road geometry, attributed elevation, vehicle properties, and declared future conditions complete the request. A future equipment-load assumption remains an assumption even when its fingerprint is recorded.

The isolated numerical worker receives that request without database or command credentials. Result validation checks its model version, source, generation, cutoff, and input, route, and vehicle fingerprints. Persistence also checks the exact durably claimed request, assignment, and controller owner before saving an immutable result. The saved estimate can therefore be traced to the state and assumptions used to calculate it.

A substituted assignment or changed request cannot be saved under the original claim. A route change can also make an earlier forecast unsuitable for current guidance while its historical record remains available.

[Input binding in `build_request`](../../src/evdt/energy/route_aware/admission.py#L183-L249) and [claim checks in `save_result`](../../src/evdt/monitoring/route_energy_views.py#L207-L282). The [connected lifecycle verification](../verification/energy-geographic.md#connected-lifecycle-compatibility) records assignment-substitution rejection, immutable writes, role restrictions, restoration, and interrupted-job reconciliation. These checks establish traceability; the separate geographic accuracy results compare forecasts with SUMO battery readings on real roads and elevation.

## Vehicle motion and battery energy

The planner starts with the last accepted position, speed and state of charge. It works backward from upcoming stops and speed restrictions to determine the latest feasible braking points. A forward pass then limits acceleration from the measured speed. This produces a speed profile that accounts for both the road geometry and the stops ahead.

For each interval of up to 0.2 seconds, DriveTwin uses the work–energy theorem to calculate the mechanical work required at the wheels.

| Contribution | Work in joules | Physical meaning |
|---|---|---|
| Change in speed | ½ m<sub>eff</sub> (v₂² − v₁²) | Effective mass includes the rotating components. Braking makes this term negative. |
| Change in height | m g Δh | A descent returns potential energy. A climb requires work proportional to the loaded mass. |
| Rolling resistance | C<sub>rr</sub> m g cos(θ) Δs | The effective coefficient includes road condition. The normal force varies with slope. |
| Aerodynamic drag | ½ ρ C<sub>d</sub> A ‖u‖ u<sub>∥</sub> Δs | Relative air speed and its component along the road account for wind direction. |

The sum gives wheel work. On a powered segment the drivetrain draws energy from the battery, with losses set by its efficiency. During deceleration, recoverable energy supplies the vehicle’s equipment first. The remaining energy can flow into the pack up to its power and capacity limits. Equipment can also drain the battery while the vehicle is stationary.

**Stored energy at the end of the interval = starting energy − battery draw + battery recovery.**

Dividing stored energy by nominal capacity gives the state of charge as a fraction. The advisor checks every interval because the minimum can occur before the destination. In the [Mount Royal example](../verification/moving-bus-charging.md#mount-royal-connected-rehearsal), the forecast drops to 9.78% on the climb and recovers to 10.21% at arrival. Checking the destination alone would miss the violation of the 10% reserve.

[Motion planning](../../src/evdt/energy/route_aware/motion.py#L368) · [Work and energy integration](../../src/evdt/energy/route_aware/ledger.py#L83-L375) · [Energy model](../models/route-aware-energy.md#work-and-battery-accounting) · [Dashboard forecast](dashboard-walkthrough.md#energy-forecast)

## Charging approval through observed effect

For each reachable bay, the [charging search](../../src/evdt/energy/moving_charge_search.py#L35-L162) compares several target charge levels. It includes energy consumed on the way to the bay, the equipment load while waiting, transfer time and the rest of the route. It discards a plan if the battery would cross the reserve at any stage. Among feasible plans, the earliest predicted arrival wins. On the downtown Montréal route, bay 1 was closer but occupied. Bay 2 offered the shorter total trip.

Operator approval identifies the selected bay and departure target. The command service checks the offer, station, route progress and deadlines again before recording permission to apply the stop. The adapter checks the current lane, braking distance and order of passenger stops before changing the simulation.

An applied acknowledgment records SUMO's acceptance of the requested stop. Later battery device and movement observations establish whether charging and resumption occurred. They return through the telemetry path in the diagram.

The [public recording](../verification/browser-demo.md#montréal-trip-comparison) applies the stop at 39 seconds. The following timing and independent meter check come from a separate run on the same route.

The [connected Montréal case](../verification/moving-bus-charging.md#connected-montréal-case) started at 11.6% charge and approved a 12% departure target:

| Observation | Working time | Meaning |
|---|---:|---|
| Stop accepted | 7.0 s | SUMO scheduled the stop |
| Charging observed | 163.2 s | The battery device reported transfer at the selected bay |
| Motion resumed | 263.8 s | The target had been reached and the bus moved again |

The independent SUMO station export and adapter each measured **4.192 kWh** delivered. The bus reached its destination at working second 696 with a lowest recorded charge of 10.720%. All 696 telemetry messages reconciled to their committed bytes.

An expired offer or a veto committed before the grant prevents handoff. Once a grant is committed, a lost response cannot authorize another grant for the same stop. The journal preserves the uncertain outcome rather than repeating an action whose effect may already have occurred.

[The durable one-use `grant`](../../src/evdt/moving_charge_journal.py#L148-L169) and [later effect observations in `observe`](../../src/evdt/monitoring/moving_charge_executor.py#L476-L521). The [charging verification record](../verification/moving-bus-charging.md) separately records restart fencing, duplicate rejection, veto, and database restoration alongside the connected result.

The [release acceptance](../release/verification.md) and [moving-bus operating scope](../verification/moving-bus-charging.md#operating-scope) define the supported configurations. These simulation results preserve separate evidence for delivery, prediction, authorization, acknowledgment, and observed effect.
