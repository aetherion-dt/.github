<p align="center">
  <a href="https://atrn.ai/en/"><img src="https://atrn.ai/img/og-en.jpg" alt="Aetherion — Run buildings like software." width="100%"></a>
</p>

<p align="center"><b>English</b> · <a href="https://github.com/aetherion-dt/.github/blob/main/profile/README.ko.md">한국어</a> · <a href="https://github.com/aetherion-dt/.github/blob/main/profile/README.ja.md">日本語</a></p>

<p align="center">
  <b>BIM · Energy Simulation · Digital Twin</b><br>
  Aetherion builds <b>FACADE</b>, a building digital twin platform, and delivers BIM production and EnergyPlus-based energy simulation as one team. Seoul, Korea.
</p>

<p align="center">
  <a href="https://atrn.ai/en/">Website</a> ·
  <a href="https://www.youtube.com/watch?v=89jegSoIGGw">Product tour</a> ·
  <a href="https://www.linkedin.com/company/aetherion-dt">LinkedIn</a> ·
  <a href="https://www.youtube.com/@aetherion-dt">YouTube</a> ·
  <a href="mailto:atrn@atrn.ai">atrn@atrn.ai</a>
</p>

---

## Aetherion Open Source

Simulated operations · [Compare lighting at 10 sites](https://labs.atrn.ai/demo/building-gym/lighting/studio.html?site=sg) · [Ventilation across 100 floors](https://labs.atrn.ai/demo/building-failure-lab/campus/campus.html) · [Find missing occupancy data](https://labs.atrn.ai/demo/occupancy-engine/campus/scale.html?role=desk) · [Search 600 meeting rooms](https://labs.atrn.ai/demo/room-intelligence/campus/campus.html?role=staff) · [Morning elevator demand](https://labs.atrn.ai/demo/elevator-lab/campus/peak.html) · [Compare room noise](https://acoustic.atrn.ai/rooms/?scale=campus&role=desk) · [District operations and inspections](https://city.atrn.ai/?role=desk&scale=100)


**[Explore Aetherion Open Source ↗](https://labs.atrn.ai/?lang=en)**

Explore eight open-source experiments in the browser. Each guide includes a reproducible example and the limits of the model.

### 01　Acoustic Studio

<a href="https://acoustic.atrn.ai/"><img width="100%" src="https://raw.githubusercontent.com/aetherion-dt/acoustic-studio/main/acoustic-v26.png" alt="Acoustic Studio · V26"></a>

**Compare your room before and after a change.** Keep your phone still, run three sweeps and pin the result. Close the curtains and check again. In 3D, compare speaker positions and preview an absorber.

<b><a href="https://acoustic.atrn.ai/">Open live demo ↗</a></b> · <a href="https://github.com/aetherion-dt/acoustic-studio">Code</a><br> <a href="https://github.com/aetherion-dt/acoustic-studio#english-guide">Mobile guide</a>

<sub>Select EN → Measure → Phone only. Relative readings depend on the device.</sub>

### 02　Edge Vision

<a href="https://vision.atrn.ai/watch.html?lang=en"><img width="100%" src="https://raw.githubusercontent.com/aetherion-dt/aetherion-edge-vision/main/docs/images/watch.jpg" alt="Two models detecting people in a parking lot"></a>

<p>Compare two AI models on the same video frame. Jump to the next moment when their person counts differ.</p>

<b><a href="https://vision.atrn.ai/watch.html?lang=en">Compare four scenes ↗</a></b> · <a href="https://github.com/aetherion-dt/aetherion-edge-vision">Code</a><br>

<sub><a href="https://github.com/aetherion-dt/aetherion-edge-vision/blob/main/media/SOURCES.md">Video source</a> · MEVA KF1 · Kitware / IARPA · <a href="https://creativecommons.org/licenses/by/4.0/">CC BY 4.0</a></sub>

### 03　Open City

Change a bus route and compare which stops are within walking distance of both shops and public facilities. The simulation measures proximity, not crossing safety.

**[Explore the city ↗](https://city.atrn.ai/)** · [Source code](https://github.com/aetherion-dt/open-city-oss) · [Map and image credits](https://github.com/aetherion-dt/open-city-oss/blob/main/docs/notices/README.md)

### 04　Elevator Lab

[Replay elevator queues by dispatch policy](https://labs.atrn.ai/demo/elevator-lab/?lang=en)

[![Which dispatch policy cuts long waits?](https://labs.atrn.ai/elevator-lab.png)](https://labs.atrn.ai/demo/elevator-lab/)

**Which dispatch policy cuts long waits?** Choose Overload · 900 and enable Clear remaining riders in Settings. Select 10 min. At ten minutes, FIFO leads by five seconds among those already aboard. Including everyone reverses the result. P95 is 2,405 seconds for FIFO and 2,357 for zoning.

**[Open demo ↗](https://labs.atrn.ai/demo/elevator-lab/)** · [Guide](https://labs.atrn.ai/elevator-lab/) · [Source code](https://github.com/aetherion-dt/elevator-lab) · MIT

### 05　Building Failure Lab

[![Which rooms get air back first?](https://labs.atrn.ai/building-failure-lab.png)](https://labs.atrn.ai/demo/building-failure-lab/)

**Which rooms get air back first?** Rotate the 3D model and select Forum. At minute 25 the standby fan restores supply to North. Switch to Start fails to compare 32 people without supply with 72 at the same instant.

**[Open demo ↗](https://labs.atrn.ai/demo/building-failure-lab/)** · [Guide](https://labs.atrn.ai/building-failure-lab/) · [Source code](https://github.com/aetherion-dt/building-failure-lab) · MIT

[Air Quality Replay · What if the hood starts late?](https://labs.atrn.ai/demo/building-failure-lab/air-replay/) · [GitHub](https://github.com/aetherion-dt/building-failure-lab/tree/main/air-replay)

### 06　Building Gym

[Check weekend and holiday forecasts](https://labs.atrn.ai/demo/building-gym/operations/?lang=en&role=year#calendarReview) · [Compare HVAC fault and normal periods](https://labs.atrn.ai/demo/building-gym/operations/?lang=en&role=portfolio&review=hvac)

[Compare buildings](https://labs.atrn.ai/demo/building-gym/operations/?lang=en&role=portfolio) · Find repeated nighttime spikes in office meter data or prioritize simulated lighting faults.

[Check unoccupied rooms in 3D](https://labs.atrn.ai/demo/building-gym/operations/?lang=en&role=owner#idlePanel) · Compare switch-off delays and replay their effect on lighting and HVAC demand.

[Review seasonal demand and forecast errors](https://labs.atrn.ai/demo/building-gym/operations/?lang=en&role=year). Replay the 2025 weather record in 3D and compare cumulative electricity use. Check daily forecasts against TalTech meters and independent electricity records from Portugal.

[Compare lighting, heating and cooling electricity](https://labs.atrn.ai/demo/building-gym/operations/?lang=en&role=owner) across 24 simulated rooms. Pick an hour to inspect the room with the highest demand at the peak minute.

[![What does delayed cooling save?](https://labs.atrn.ai/building-gym.png)](https://labs.atrn.ai/demo/building-gym/)

**What does delayed cooling save?** In summer with seed 42 and 6 kW capacity, occupancy control uses 70.57 kWh versus 106.27 kWh. Occupied hours outside the comfort band rise from zero to six. Switch the temperature signal off to test missing readings.

[Lighting simulation (KO) · 3D](https://labs.atrn.ai/demo/building-gym/lighting/twin.html) · [48,000](https://labs.atrn.ai/demo/building-gym/lighting/)

**[Open demo ↗](https://labs.atrn.ai/demo/building-gym/)** · [Guide](https://labs.atrn.ai/building-gym/) · [Source code](https://github.com/aetherion-dt/building-gym) · MIT

### 07　Occupancy Engine

[![Empty floor or missing data?](https://labs.atrn.ai/occupancy-engine.png)](https://labs.atrn.ai/demo/occupancy-engine/)

**Empty floor or missing data?** Compare occupancy estimates across five floors at 15-minute intervals.

[Demo](https://labs.atrn.ai/demo/occupancy-engine/) · [Labs](https://labs.atrn.ai/occupancy-engine/) · [GitHub](https://github.com/aetherion-dt/occupancy-engine) · MIT

### 08　Room Intelligence

[![Which room fits your team?](https://labs.atrn.ai/room-intelligence.png)](https://labs.atrn.ai/demo/room-intelligence/visitor.html)

**Which room fits your team?** Find a room by time, capacity and equipment.

[Demo](https://labs.atrn.ai/demo/room-intelligence/visitor.html) · [Labs](https://labs.atrn.ai/room-intelligence/) · [GitHub](https://github.com/aetherion-dt/room-intelligence) · MIT

### What we do
- **From design file to operations.** A BIM model becomes a live operations view: equipment, sensors and alerts located in 3D.
- **Ask the building.** An AI assistant answers questions about the building and shows the equipment and data behind each answer in 3D.
- **Energy you can plan.** EnergyPlus-based simulation for retrofit and operating decisions.
- **Fits existing buildings.** Connects over BACnet/IP and Modbus, the protocols buildings already use; runs in the cloud or on a closed network.

### Where it runs
- **Factorial Seongsu, Seoul** — the first building in Korea to earn SmartScore Gold. We co-delivered the digital twin domain with Samsung Electronics b.IoT, with more than 1,000 control points on one platform. ([reference](https://atrn.ai/en/reference/))
- **EHWA building, Seoul** — our own office building, run as a FACADE twin. ([case study](https://atrn.ai/en/insights/ehwa-building-digital-twin/) · [video](https://www.youtube.com/watch?v=rLwOPrdK5wM))

### Meet us at CES 2027
MOLIT AX-Sprint Pavilion, **booth 36111**, LVCC South Hall 2, Las Vegas · Jan 6–9, 2027 ([details](https://atrn.ai/en/insights/ces-2027/))

### Read more
[BIM to digital twin](https://atrn.ai/en/insights/bim-to-digital-twin/) · [Digital twin checklist](https://atrn.ai/en/insights/digital-twin-checklist/) · [Building data glossary](https://atrn.ai/en/insights/building-data-glossary/)
