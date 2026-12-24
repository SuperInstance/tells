# Tells

*Named for a sailor's tells — the little streamers on a sail that reveal what the wind is doing.*

**What runs:** a host-side simulator of the radio, the claim ceremony and the
compass math ([sim/](sim/README.md), Python, standard library only). **What is
design:** everything that involves hardware. No firmware or gateway software
exists yet, and nothing has run on an ESP32 or a boat.

## Run it

```bash
git clone https://github.com/SuperInstance/tells.git
cd tells/sim
python3 -m unittest discover -v   # 60 tests, under a minute
python3 run_sim.py                # the compass line, three noise regimes
```

In the simulator's correlated-error regime, six tells on a 15 m baseline settle
to a few degrees of heading error. White noise alone would look much better,
and the demo prints both so you can see the difference. These are simulated GNSS
errors, not measurements; [sim/SWEEP.md](sim/SWEEP.md) has the full grid.

## The idea

A **tell** is a small, sealed, single-purpose sensor node: an ESP32, one payload
(GPS in the reference design), a battery, and a small solar panel. You stick it
somewhere and it just works — for seasons. Tells find each other on their own over
**ESP-NOW**, with **no leader among them**: power a few on near each other and
they hear each other. (The first draft said they form a mesh that knows it's a
mesh. The [design](DESIGN.md) now sends traffic in a slotted star to one
gateway, and keeps the mesh as what the tells *observe* of one another.)

- **Leaderless.** No node is in charge. Discovery is organic: nodes beacon,
  listen, and keep peer tables. Kill any tell and the rest carry on. The gateway
  is the one part that is not spare.
- **Claimed, not configured.** A gateway (specified in [GATEWAY.md](GATEWAY.md); it needs its own
  ESP32 radio) claims unclaimed nodes into a *fleet* — "these belong to this
  boat." New nodes are claimed the same way when they're installed. One button
  on the node: long-press re-enters pairing, longer-press restores factory state.
- **Frugal.** Telemetry is milliwatt-cheap, so nodes whisper in short scheduled
  slots and sleep deeply between duties, topping up their batteries whenever the sun
  is up. If nobody is listening, they idle down to almost nothing.
- **Single-purpose by design.** A tell knows one thing and knows it well. Rich
  interpretation lives up the ladder — gateway, Jetson, cloud — never in the node.

## Reference mission: the compass line

Half a dozen GPS tells spaced along a 50-foot boat. No single GPS can say which
way a nearly-stationary boat is pointing — but a line of them, reporting
asynchronously and fused over time, yields heading, yaw, and anchor swing that
no one node possesses. The compass exists only at the fleet level.

## Status

Design + host-side simulation first (the protocol and fusion math can be
exercised without hardware). Firmware targets ESP-IDF on ESP32-S3/C6.

See [DESIGN.md](DESIGN.md) for the architecture and open questions.
