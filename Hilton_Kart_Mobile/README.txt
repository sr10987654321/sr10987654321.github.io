HILTON KART — MOBILE CUP / BUILD 06
===================================
This is the mechanics-first prototype, retaining the aerial-map school circuit
and three concept racers. Buildings and character meshes are still simplified.

PRACTICE WITHOUT A SERVER
Open public/index.html in a current browser, or use the separate self-contained
Hilton_Kart_Speed_Practice.html download. Choose PRACTICE. On mobile use
landscape orientation; hold GAS to accelerate, drag down to reduce throttle, or release to coast and slow.
Tap/hold arrows or enable tilt to steer, DRIFT to slide, and use the lightning button for boost.
Keyboard: W/A/S/D, Space drift, Q boost. P2 uses arrow keys, Shift and Enter.

REAL MULTIPLAYER ON THE SAME WI-FI
1. Install Node.js 18 or newer (LTS recommended) on a Mac or PC from nodejs.org.
2. Extract the entire ZIP. In Terminal, change into the extracted folder, then
   run: node server.js
   Alternatively use the included Mac .command or Windows .bat launcher. If macOS
   blocks the launcher, use Terminal. No npm install or dependencies are needed.
3. The terminal prints one or more LAN URLs, e.g. http://192.168.1.25:8080.
   On each phone, connected to the same Wi-Fi, open that URL in Safari or Chrome.
   Use the LAN URL, NOT localhost. Allow incoming connections if the firewall asks.
4. Select LIVE MULTIPLAYER, choose a racer and enter a nickname. One player creates
   a room; the others enter the 6-character code. The host starts the race.
   Up to 8 humans; AI fills up to 5 total racers. Keep the host computer running.
5. If the phones cannot connect, check the firewall and Wi-Fi client isolation.
   School/guest Wi-Fi may block device-to-device traffic. A private network or
   a hosted server may be necessary, subject to school policies.

PLAY FROM DIFFERENT NETWORKS
Deploy the entire folder (not just the HTML) to a Node-compatible hosting service
with start command `node server.js` and the service's assigned PORT environment
variable. Both players use the same hosted HTTPS URL. GitHub Pages alone cannot
run this server. No public deployment is included. Rooms are temporary/in-memory;
server restart clears them. Do not expose the server via router port forwarding.
Use private room codes, and only share the staff likenesses/campus assets with
permission. This is a private prototype, not a hardened public service.

MECHANICS
Fixed 60 Hz simulation, momentum/grip, speed-sensitive steering, three drift boost
levels, boost pickups and pads, kerb collision response, chase camera smoothing,
analogue mobile throttle and gentle edge assist. Authoritative server with input and
state requests targeted at 20 Hz, local prediction, remote smoothing and latency
indicator. Actual frame rate/network rate depends on hardware and Wi-Fi.
Graphics auto adjusts render resolution; Performance reduces it further.

TESTING
Two emulated mobile browser clients created/joined a room, started the same race,
and received each other's movements using the real local server through a test
bridge (normal browser local network access is blocked in the test environment).
Software rendering fallback exercised; GPU and physical phone/Wi-Fi testing pending.

TILT STEERING (BUILD 05)
Choose ENABLE TILT in the garage, grant sensor access if asked, then hold the
phone in a comfortable landscape position to set its neutral point. Use CENTRE
if needed, or CENTRE TILT during a race. Gentle / Balanced / Quick change the
angle required for full steering. Touch arrows remain usable, including when
sensor data is lost. Tilt is for single-player and live rooms, not split-screen.
Most mobile browsers require a trusted HTTPS origin for orientation sensors;
plain HTTP LAN URLs and local files may block tilt. For reliable access use an
HTTPS-hosted copy of the full server (or host the standalone practice HTML on
an HTTPS static site). Tilt access must be granted on each player's own phone.
Physical phone sensor sign, sensitivity and frame-rate tests are still pending.

BUILD 05: campus-inspired cubic B-spline, 17.2-unit road (previously 9.4),
4.2-unit grass runoff each side, soft outer boundary, gentler high-speed steering,
expanded world scale, higher chase camera, larger mobile steering pads. Analogue
throttle and optional tilt retained. Use the same version on all devices.

BUILD 06: 10% higher top speed and turbo speed bonus, 5% higher acceleration,
minor high-speed yaw and grip compensation. Circuit and controls unchanged.

BUILD 07: APPLES & SHELLS
The V6 track geometry, base speeds and steering remain unchanged. Start with one
apple, collect up to three, then tap the apple button to spend one for a 2.4-second
turbo. Hold GAS during turbo for maximum speed; lifting off still slows the kart.
Blue mystery boxes award one green bouncing shell or red homing shell. Tap THROW
to launch it. A hit briefly slows the target, followed by short hit protection.
Keyboard: Q / E (P1 boost / throw); Enter / slash (P2). Gamepad: face buttons 1 / 3.
Practice and live rooms use the same item simulation; server owns live pickups,
charges, projectiles and hits. Use this version on every device. Tested item
pickups, boosts, projectile hits, eight AI finishers, emulated mobile touch taps,
and two server room clients receiving the same turbo state. Real phones, GPU
performance and end-to-end live racing with physical devices remain untested.
