# R.O.B. Vision changelog

## 0.4.3 - 2026-11-24

- Bundle Controller Router 0.4.1. The UNO Q runs R.O.B. Vision, VirtualGlove and the Controller Router page on the App Lab base image that App Lab itself uses (python-apps-base 0.13.2 today). Older copies of that image are removed when the services start, which frees about 900 MB on the UNO Q's system disk. See the [0.4.3 release notes](RELEASE_NOTES_0.4.3.md).
- The Controller Router page warns when the UNO Q's system disk has less than 1 GB free, and its Help explains how to free space.
- The Uno Q release command downloads and unpacks under the arduino home instead of `/tmp`, which is a RAM disk on the Uno Q.
- The Uno Q installer installs the boot-order and console-halt helpers itself, asking for the arduino password through `sudo`, as VirtualGlove's installer does. It still prints the `NEXT` command when it cannot ask.
- Controller Router 0.4.1 refuses a second Router installation while one is running, so R.O.B. Vision and VirtualGlove upgrades on the same Uno Q can no longer interleave.
- Controller Router no longer copies retired files or old `.before-…` backup copies into the installed Router, and removes any it finds there.
- Updated 2026-12-22: Installing R.O.B. Vision on a RetroPie console that already has VirtualGlove now assigns VirtualGlove to Player 1 instead of leaving it without a player. Buddy stays on Player 2.
- Updated 2026-12-22: Starting the UNO Q now also removes an old App Lab base image that lost its name during an App Lab update. Clean-up looked for images by name, so one could stay behind and take up about 900 MB of the small system disk. Images still in use, and images built on top of the base image, are kept.
- Updated 2026-12-22: Controller Router no longer leaves hidden `.connections.json.*` temporary files on the UNO Q.

## 0.4.2 - 2026-11-19

- Upgrading on the UNO Q keeps a single `rob-vision.previous` backup and removes older numbered copies, which previously built up on every upgrade. See the [0.4.2 release notes](RELEASE_NOTES_0.4.2.md).
- Updated 2026-11-24: installing on the UNO Q no longer stops when flashing the Controller Router Matrix sketch to the board fails once ("Upload port detection failed"). The installer now tries the flash up to three times. Upgrades keep App Lab's sketch build folder, so a changed Matrix sketch recompiles only what changed, and a rerun after a failed first install reuses that attempt's build.

## 0.4.1 - 2026-11-19

- The installer checks which device it is on before downloading. The console command on an UNO Q now stops straight away and shows the `uno-q` command instead of downloading the release and reporting an unsupported console. See the [0.4.1 release notes](RELEASE_NOTES_0.4.1.md).

## 0.4.0 - 2026-11-17

- Bundle Controller Router 0.4.0 and UNO Q runtime 0.4.0. A paired RetroPie console can halt the controller when you choose Shutdown System in EmulationStation, if you turn that on for the console in secure Setup.
- The UNO Q installer's administrator command now also installs the controller halt helper. Every portal page links to Console setup. See the [0.4.0 release notes](RELEASE_NOTES_0.4.0.md).

## 0.3.2 - 2026-11-17

- Bundle Controller Router 0.3.2 and UNO Q runtime 0.3.5. Reinstalling a product on the UNO Q no longer leaves a lasting "No such file or directory" error on the Apps page; input leases are rewritten on the next check. See the [0.3.2 release notes](RELEASE_NOTES_0.3.2.md).

## 0.3.1 - 2026-11-17

- Bundle Controller Router 0.3.1 and UNO Q runtime 0.3.4 with console pairing security fixes.
- Require the UNO Q Matrix code before Setup removes a console or changes an app's access.
- Keep Buddy on Player 2 for rollbacks as well as saves; keep Setup responsive while a console is unavailable.
- Stop the console Router keeping a CPU core busy checking for a running game and re-reading every input device each second.
- Register the console adapter's variable name and UNO Q port explicitly.
- The owner reported the requested pairing, gameplay and controller checks passed on the console and UNO Q. See the [0.3.1 release notes](RELEASE_NOTES_0.3.1.md).

## 0.3.0 - 2026-11-14

- Bundle Controller Router 0.3.0 and UNO Q runtime 0.3.3, including registered native RetroPie routing, shared Setup and entry-page recovery.
- Add optional Buddy skins, an in-browser editor and preview, a starter ZIP, and an artist guide. Game pieces retain their original artwork.
- Clarify active-console receiver and idle frame status; add supported-runtime CI and refreshed shared guides.
- The cabinet and two UNO Qs passed the scoped installation, reboot and protected-state checks in the [0.3.0 release notes](RELEASE_NOTES_0.3.0.md).

## 0.2.0 shared controller connection

- Added secure shared pairing, automatic game selection, one active input lease, and Controller Router ownership of the Matrix display.
- Added per-system player routing and Recalbox console support alongside RetroPie and Batocera.
- Retired launch-time writes to saved RetroArch configuration and the old early-start Matrix service.
- Updated built-in Help, guides, and the console list for the shared connection flow.

## 0.1.7 console registry and Buddy episodes

- Added per-console ROM registry editing, `.local` pairing resolution, and target updates when a console is re-paired to another UNO Q.
- Added capability checks and packaged Batocera wrappers for six CPU families.
- Published the three *Buddy & the Big Wide Window* newspaper episodes, updated Help and website artwork, and aligned the controller page headers.
- Replaced the original comic in release downloads while retaining it in the source archive.

## 0.1.6 complete guide set

- Added illustrated Installation & Setup, Game Manual, Technical Test Results, Engineering Journey, and Buddy Story Comic PDFs.
- Updated the Game Manual and User Guide with both Gyromite and Stack-Up game tables; revised built-in Help to point to the matching play guide and all nine PDFs.
- Updated the release package check to require the complete nine-guide set.

## 0.1.5 consolidated manuals

- Merged network architecture into the technical reference and the device list into the UNO Q setup guide.
- Updated navigation and rebuilt the four PDF manuals.

## 0.1.4 UNO Q access URLs

- UNO Q installer prints the device-specific mDNS and LAN IPv4 Mission and Setup URLs.
- Help and guides explain both address forms for any UNO Q hostname.

## 0.1.3 documentation consistency

- Aligned current Help and manuals with paired RetroPie and Batocera behaviour, Test indication, and console-neutral status.
- Rebuilt all four PDF manuals from the corrected sources.

## 0.1.2 documentation update

- Removed repeated explanations about absent robot hardware from Help and reader-facing guides. Help now gives a play tip in the sidebar.
- Rebuilt and published the manuals with the corrected wording; gameplay and platform support are unchanged.

## 0.1.1 documentation update

- Moved Buddy's optional story out of the Help setup flow and rewrote the User Guide chapter as fiction, without project-planning commentary.
- Corrected guide cover labels, platform names, and technical-reference opening; added a documentation standard and rebuilt all four PDFs.
- Updated the versioned one-command installer links for this documentation patch.

## 0.1.0 release candidate

- Added a checksum-pinned, one-command installer for the UNO Q and a common RetroPie/Batocera console installer.
- Made first-time pairing start the receiver and map RetroPie Player 2 automatically; added a re-pair option.
- Added Batocera board/version preflight, MIT licensing, release packaging, updated Help and guides, and rebuilt PDFs.



## Automatic game Test light — 25 September 2026

- Gyromite and Stack-Up Test signals now blink R.O.B.'s red light automatically when linked game frames arrive. The UNO Q matrix also switches to its pulsing T and returns to the game face when the signal ends.
- Removed the Setup arming button and updated the panel, Help, and printable guides. A separate ready-light command still shows a steady light; neither signal moves the virtual robot.
- Limited the steady READY indication to one second after a live Stack-Up Test exit left the UNO Q matrix showing T after the flashes stopped.

## Stack-Up block alignment — 25 September 2026

- Made each virtual block one visible hand level tall in the Live Model, with a glow on the block R.O.B. can grip.
- Drew the blocks in front of the arm linkage and put the two hands at the sides of a carried or placed stack.
- Matched hand height to each tray's perspective, so the gripped block sits in the middle of both hands throughout a carry.
- Updated the Game Table and Accessory Bay block stacks to match, and made the Game Piece card show the selected or carried colours as they change.
- Clarified that the UNO Q installer includes the matrix display sketch and App Lab compiles and uploads it on start.

## Development installers — 25 September 2026

- Added repeatable UNO Q App Lab and standard RetroPie installers, with app staging, private token preservation, frame wrapper builds, selective NES launch choices, runcommand hook merging, and service setup.
- Added a post-pairing step that detects the virtual Controller 2 joystick and writes its NES mapping without changing Player 1. Adjusted the installer for RetroPie's Python 3.7 and for the virtual joystick's brief restart delay.
- Ran an in-place upgrade and repeat install on `retropie.local`: both wrappers built, the paired receiver stayed online, Gyromite and Stack-Up launch/end hooks selected and cleared the UNO Q game, and joystick 1 was mapped once. A blank-device install and new gameplay session remain untested.
- Confirmed the published `dev` archive installs over the existing SSH link. The private repository requires GitHub authentication for a direct clone, so the guide now offers an SSH archive transfer path that keeps GitHub credentials off the devices.
- Ran two in-place UNO Q App Lab upgrades on `arduiain.local`, preserving the controller token and generated dependency/cache folders. A further live upgrade verified automatic App Lab stop and restart, connected matrix bridge, working panel pages, and preserved RetroPie pairing. The installer restores the previous app if the new version fails to start.

## Buddy in the guides — 25 September 2026

- Added Buddy's original character portrait and a Meet Buddy introduction to the editable User Guide.
- Rebuilt all four printable manuals with Buddy on their covers; the Quick Reference includes a small portrait without changing its single-page layout.
- Kept gameplay screenshots and matrix diagrams tied to the actual interface and sketch. The web interface is unchanged by this documentation update.

## Frame-only runtime — 25 September 2026

- Removed camera capture, sampled-light decoding, OpenCV dependency, camera recovery helpers, camera controls, and stale setup screenshots. RetroPie FCEUmm and Nestopia wrappers are now the only automatic command sources.
- Added Test-mode signal detection from rendered game frames, forwarded through the authenticated RetroPie receiver to the UNO Q. This path passed local tests and awaits a live Test-mode check.
- Updated current guides and printable editions for the frame-only architecture. Earlier camera entries below remain historical research.

## Kiyo Pro camera commissioning — 25 September 2026

- Confirmed VirtualGlove's 640×480, roughly 60 fps isolated Kiyo Pro capture result applies to this UNO Q only after a temporary HDR-off camera setting. R.O.B. Vision initially received about 30 fps with the default YUYV path; after the setting it received about 60 fps.
- Added USB identity-checked Kiyo Pro setup at camera start and 640×480 MJPEG negotiation. Other cameras continue through the general OpenCV path. The setting is temporary and does not save to the camera.
- Changed the live frame-rate display to a four-second delivered-frame measurement because instantaneous intervals overstated the rate during buffered bursts. Gyromite Test mode is armed, but no optical command or Test flash has been confirmed yet.

## Illustrated guides — 24 September 2026

- Added frame-by-frame 13×8 matrix display images, captured the live Mission and Setup pages, and placed the relevant screenshots in the editable guides and printable manuals.
- Added a standalone printable Matrix Display Guide and included its illustrations in the Technical Reference.
- Published all four printable guides through the UNO Q Help page for local download, without requiring GitHub access.

## Unified Mission and Setup status — 24 September 2026

- Both pages now use the same short game/controller top-bar label, including **GYROMITE / CONNECTED**. RetroPie, camera, and Test indicators use shared wording; controller loss clears stale Setup statuses.

## Built-in Help — 24 September 2026

- Added a searchable Help page inside the dashboard with setup, Gyromite, Stack-Up, controls, status, troubleshooting, and FAQ content. Linked it from Mission and Setup, with contextual Setup links.

## Documentation sync — 24 September 2026

- Updated live architecture, setup, player, camera, network, configuration, and verification guides against current UNO Q and RetroPie code and test evidence. Regenerated the three printable editions. Historical entries below remain a record of earlier project stages.


## Mission game-status labels — 24 September 2026

- Show the selected Gyromite or Stack-Up game beside RetroPie link status on the Mission page, matching the game context visible on Setup.
- Keep the game name in Pose Preview when no camera is attached, and replace the static footer's stale offline claim. The live device was checked with Gyromite selected and RetroPie online.

## Camera-rate correction — 24 September 2026

- Changed the OpenCV camera request from 120 to 60 fps and updated Setup feedback for actual 30–60 fps cameras. The delivered frame rate remains measured, not assumed.
- Added deterministic 30/60 fps jitter checks and a sampled-frame ambiguity guard. The original 60 fps decoder sometimes turned a missed one-frame pulse into the wrong command. The guard rejects uncertain traces; it accepted 667 of 900 simulated 60 fps transmissions correctly and rejected the remainder, with no wrong actions in this run or ten additional seeds. This remains below reliable-play quality until the chosen camera and display are tested; an emulator-side command hook is the likely fallback if misses persist.

## UNO Q network status counterpart — 24 September 2026

- Added R.O.B. Vision versions of the VirtualGlove host Wi-Fi status sampler, service, and timer. They publish physical Wi-Fi/Ethernet link health and broadcast addresses without network names or credentials.
- Verified the sampler once on the UNO Q and validated the service and timer with systemd. The existing Avahi daemon already provides `arduiain.local`; no mDNS configuration was replaced.

## UNO Q host helper counterparts — 24 September 2026

- Added R.O.B. Vision versions of the VirtualGlove camera recovery, shutdown, and early-start host files, plus the companion early-start script. Paths, markers, enrollment, and service names are project-specific.
- Kept the network-hub safeguard for the camera recovery helper: when camera-port power cycling is unavailable, it refuses to reset a hub that carries Ethernet. Added isolated tests for enrollment, that refusal, and a supported camera-port cycle.
- Documented that the host helpers are not yet installed or wired into the Setup page's camera reconnect action.

## Unattended two-game verification — 24 September 2026

- Added independent optical-command-to-model flow tests for Gyromite and Stack-Up, including pad release, grouped block transfer, collision rejection, and game-specific command isolation.
- Made the RetroPie receiver recover the active game after a UNO Q restart by reading the exact RetroPie RetroArch launch and replaying the authenticated launch event. Verified recovery against a live Gyromite session; virtual buttons remain released when no matching Gyromite process is active.
- Booted the supplied Stack-Up ROM in a displayless RetroArch smoke test and confirmed the supplied ZIP ROM hashes match the documented command tables. See the [unattended test report](UNATTENDED_TEST_REPORT_2026-09-24.md) for evidence and remaining camera/display limits.

## UNO Q matrix display — 24 September 2026

- Added an App Lab microcontroller sketch for the built-in 13×8 blue matrix: startup hourglass, idle eyes, Gyromite and Stack-Up title marks with animated eyes, Test `T`, pairing `P`, and fault `X`.
- Added a Linux Router Bridge sender driven by the controller's game, camera, Test, and accepted-action state. A heartbeat returns the sketch to the hourglass if the Linux side disappears.
- The physical sketch compiled and uploaded on the UNO Q and the bridge endpoint responded. Direct visual confirmation of each matrix animation remains pending.

## Setup and live controls — 24 September 2026

- Added a Setup page with certificate-pinned one-time RetroPie pairing, receiver status, camera alignment preview, game Test mode ready-light acknowledgement, Gyromite Fast Gates, and six Stack-Up command checks.
- Moved the Game Table beside Pose Preview and System Vitals, and removed the secondary camera tile from Mission Control.
- Verified both Gyromite gate colours during live Game A play. UNO Q camera capture remains unverified until a camera is attached.

## Local controller and camera path — 24 September 2026

- Moved Pose Preview above System Vitals and made its live controls send commands to an authoritative Python controller service.
- Added ROM-pattern optical decoding, optional OpenCV camera capture with measured fps, exact-name launch notification, and shared Stack-Up/Gyromite virtual state.
- Added a live dashboard at port 8766 while retaining the static scripted preview. Camera and button-return hardware remain to be validated.
- Added synthetic decoder/model tests and updated the user and technical guides.

## Stack-Up grouped carries — 24 September 2026

- Added a browser virtual Stack-Up controller with five ordered tray stacks, six height levels, five stations, open/closed hands, and an ordered carried block segment. Invalid moves leave the model unchanged.
- Updated the demo to transfer red alone, then blue and white together. Live Model, Accessory Bay, and Game Table now render the same changing block state.
- Made the Stack-Up command buttons interactive in local simulation and added five model tests for grouped carries, conservation, bounds, and blocked moves.
- Renamed Free Play to Pose Lab and removed its stray gyro artwork; it remains a character-only motion sandbox.

## Virtual robot scope and finite Gyromite demo — 24 September 2026

- Confirmed the UNO Q will own a virtual R.O.B. and accessory state; no physical robot or game pieces are planned. Earlier physical-build entries below are historical and superseded.
- Added an unspun held one-gate press, independent gyro spin-down, one re-spin recovery per gyro, and final return to both holders. The scripted demo now stops.
- Reworked the user, system, network, setup, and verification guides around the virtual controller and its Gyromite LAN button return path.

## Display direction update — 24 September 2026

- Made a responsive browser dashboard on laptop, iPad, or phone the primary display, replacing the planned base-mounted panel.
- Added a game-table illustration for both accessory sets and a small placeholder for an optional camera facing the physical robot. The head camera remains dedicated to game-screen flashes and alignment diagnostics.
- Updated hardware, network, player, and verification guides for this display arrangement. The preview is still simulated; no live video or telemetry is connected.

## Design preview 0.1 — 24 September 2026

- Created the original interactive dashboard simulation with three accessory modes, direct controls, activity feed, and simulated stop/reset.
- Chose a close R.O.B. silhouette; the initial base-display idea was superseded by the browser dashboard above.
- Defined the UNO Q Linux/MCU split and Wi-Fi/Ethernet cabinet connection.
- Made a head camera watching Gyromite and Stack-Up flashes on a modern LCD/OLED the primary game input; emulator hooks remain optional.
- Defined sensor-confirmed tray feedback to a RetroPie virtual second controller.
- Added design-stage user, gameplay, installation, hardware, technical, configuration, troubleshooting, verification, safety, rights, and quick-reference guides.
- Incorporated the original R.O.B. instruction manual as a cited historical reference for optical test/ready/busy behaviour, setup hazards, and modern display acceptance tests.
- Incorporated the Gyromite instruction booklet as a cited reference for Direct/Game A/Game B flow, two-gyro play, fixture roles, and tray/button mapping tests.
- Incorporated the Stack-Up instruction booklet scan as a cited reference for five numbered trays, ring-shaped pieces, Direct/Memory/Bingo modes, Memory timing, and Bingo's ambiguous simultaneous-command case.
- Added a local, exact-filename Gyromite/Stack-Up launch resolver and registry for the supplied `.zip`, `.7z`, and `.nes` names, plus tests and a planned RetroPie start/end notification contract. No hook or network receiver is installed.

No physical robot, camera decoder, network receiver, ROM interface, or installer is included in this version.
