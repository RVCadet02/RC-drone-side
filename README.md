# RC-drone-side

🛰️ Long-Range Telemetry Downlink — MAVLink to LoRa Bridge

Flying far means losing sight of what's actually happening up there — unless you've got a solid telemetry link beaming data back. This module turns your flight controller's MAVLink stream into a long-range telemetry downlink using a LoRa (SX127x-based) radio, letting you monitor your aircraft's vitals from kilometers away, well past where standard telemetry radios tap out.

On the aircraft, the flight controller streams MAVLink over UART directly into a DMA-buffered ring buffer, so not a single byte gets dropped even while the main loop is busy doing other things. A lightweight parser picks through this stream in real time, decoding the messages that actually matter for a ground pilot: HEARTBEAT for arm state and flight mode, ATTITUDE for yaw, GLOBAL_POSITION_INT for GPS lat/lon and altitude, SYS_STATUS for battery voltage and current, and GPS_RAW_INT for satellite count. No bloated telemetry stack, no unnecessary overhead — just the fields a ground station actually needs.
<p align="center">
  <img src="stm32 black pill.jpg" width="400" alt="Digilent Nexys 4 DDR FPGA board">
</p>
Once decoded, all of that data gets squeezed into a tight 28-byte binary packet — floats and integers packed byte-for-byte with zero wasted space — and fired off over LoRa every second. Why LoRa? Because its long-range, low-bandwidth nature is perfect for telemetry: you don't need megabits per second to know your battery's at 78% and you're still 3km out — you just need the packet to actually arrive, and LoRa's spread-spectrum modulation means it will, long after WiFi and even many RC links have given up.

The end result is a telemetry system that rides shotgun with your long-range RC link, giving your ground station eyes on attitude, position, altitude, and battery health — no matter how far you've pushed the mission. 🛰️🔋📡
