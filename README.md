<p align="center">
  <a href="https://velorush.cc/"><img src="velorush.webp" width="100%" alt="VeloRush — World Tour. Cycling through Tokyo Neon at night."></a>
</p>

<p align="center">
  <a href="https://velorush.cc/"><img src="play.png" width="48%" alt="Play in your browser"></a>
  <a href="https://github.com/velorush/web/releases/download/v1.0.4-rc.9/VeloRush-1.0.4-rc.9.apk"><img src="android.png" width="48%" alt="Download the Android APK"></a>
</p>

<p align="center">
  <strong>Indoor cycling meets the pixel arcade.</strong><br>
  12 courses · 2–8 riders online · FIT export<br>
  <a href="https://github.com/velorush/web/releases/tag/v1.0.4-rc.9">v1.0.4-rc.9 · Release notes and checksum</a>
</p>

![Gameplay with the Sony PVM CRT filter — Heart of Tyrol, Land of Smiles and Death Valley](worlds.webp)

## Performance update · RC2

The renderer now remembers shader settings between frames. In a six-scene Chromium test it sent 6 parameter updates over 18 frames after setup, down from 258 in RC1. In a separate check, 72 gameplay frames matched RC1 across all 12 courses. [Open Discover VeloRush](https://velorush.cc/) in the main menu for the illustrated changelog.

## Your first ride

Climb the Stelvio on a smart trainer, take a power meter through Tokyo or try a one-kilometre sprint on Redline. You can also explore all twelve courses in **Demo** with a keyboard or touchscreen.

1. Open **Devices** and choose **Demo** to try the game without sensors. For a live ride, pair a power meter or smart trainer and choose it as the ride input. A heart rate monitor is optional.
2. Select your rider. Set your weight and FTP in settings if you know them.
3. Choose **Start Ride → New Ride**, select a course and start pedalling. In demo mode, use the on-screen controls to change your effort.
4. Save your activity with **Export FIT** before leaving the results. Demo exports are for testing. Synthetic route coordinates are optional.

For Bluetooth on the web, use a supported browser such as Chrome or Edge over HTTPS. Close other apps that have control of the trainer. Start with a comfortable resistance level. At the default 75%, an 8% climb requests a 6% trainer gradient, subject to the trainer’s limits. ERG workouts and the FTP test use prescribed power targets.

## Choose a course

| Ride | Courses |
|---|---|
| Mountain roads | Dolomites, Stelvio, Heart of Tyrol |
| City, coast and desert | Tokyo Neon, Miami Beach, Death Valley |
| Forest and exploration | Nordic Pines, Lost Civilization, Land of Smiles, The Halo |
| Timed challenges | Hillclimb Challenge, Redline |

Use **Training** for structured sessions, **FTP Test** for the ramp assessment and **Garage** for unlocked equipment. During the FTP test, hold the prescribed effort and cadence. If performance is uneven on an older tablet, reduce the effects quality in **FX**.

## Ride together

**Multiplayer Demo** lets you practise offline against up to three AI rivals. Choose Easy, Normal or Hard to set their cruising power to 75%, 95% or 110% of your FTP. Practice leaves XP and personal records unchanged.

Use the same version on every device. In **Multiplayer**, one rider chooses **Create Room** and privately shares all four digits. Friends enter the code and choose **Join Room**. The host approves each rider. Guests choose **Ready**, then the host selects **Start Together**. Keep the host device awake and the game in the foreground.

Room setup uses an internet signaling service. The host coordinates the ride over WebRTC. Peers may see network addresses, your chosen name, power, heart rate when available, and ride progress. Only join people you trust. If room setup fails, check access to the signaling service. A two-rider manual invite is also available. Restrictive networks may require a TURN relay.

## Android installation and saves

Use the Android link above on a device running Android 8 or later with an up-to-date Android System WebView. Allow installation from your browser if prompted. You can turn that permission off after installation. Keep your existing installation and install the update over it to retain local progress. Do not uninstall or clear app data to resolve an update problem.

The web game and Android app check free play with VeloRush.cc before new rides. The check sends no rider or workout data. When offline, Android uses the last available setting and defaults to free on first use. You can finish and export an existing ride. The browser and app keep separate local saves. Browser progress belongs to the browser profile and site where you rode. Keep using the [official web address](https://velorush.cc/) and the same browser profile. Clearing site data removes local progress.

## Support and feedback

VeloRush is an independent passion project by Patrick Paulmichl. **Support VeloRush** in the game opens voluntary contribution options. You can include a suggestion in your PayPal message. Contributions do not unlock features, give priority or guarantee a change.

[Report a problem or suggest a feature for free](https://github.com/velorush/web/issues). Avoid posting health data, private room codes or activity files in public issues.

© 2026 Patrick Paulmichl. [Proprietary licence](LICENSE.TXT) · [Third-party notices](NOTICES.txt)
