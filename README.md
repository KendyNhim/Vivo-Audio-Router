Audio Switch
A lightweight Android app that toggles audio output with a volume chord.
📖 Overview
Audio Switch lets you switch audio output between the phone’s built‑in speaker and a paired Bluetooth headset using a simple Volume Up + Volume Down chord gesture. The app runs an accessibility service that filters hardware key events, routes the audio via the privileged MODIFY_AUDIO_ROUTING call, and displays a dark pill‑shaped overlay (styled after OriginOS’s floating toast) to show the new output instantly.
Key Features
- Volume chord gesture – press Volume Up and Volume Down together (300 ms window, 600 ms debounce).
- Dark pill overlay – shows an icon, title and subtitle for 2 seconds (e.g., “Phone speaker / Headset audio separated”).
- No notification permission – the pill is an accessibility overlay, not a notification.
- Media‑only routing – only strategy 0 (media) is pinned, so calls, ringtone and alarms stay on the headset.
- Shizuku‑driven – the privileged audio call is performed by Shizuku (no root required).
- Device‑verified – tested on vivo V2366GA (OriginOS 7.0, Android 17).
Requirements
- Android 12+ (tested on Android 17).
- Shizuku installed (wireless debugging or USB).
- Accessibility service enabled: Settings → Accessibility → Downloaded services → Audio switch keys.
- Bluetooth headset must be connected for the chord to work.
Installation
1. Install the APK (APK provided in the repository).
2. Open the app once.
3. Tap “SHIZUKU SETUP” → enable Shizuku (wireless debugging or USB).
4. Grant Shizuku permission and accessibility permission when prompted.
5. The app will show a “Volume keys setup” button – tap it to enable the volume‑key listener.
Note: The first switch after a reboot or Shizuku restart may take ~1 s; subsequent switches are ~0.7‑1.0 s.
Usage
1. Open the app and ensure the “Volume keys setup” button is tapped.
2. Connect a Bluetooth headset.
3. Press Volume Up + Volume Down together.
4. A dark pill appears at the bottom of the screen showing the new output (speaker or headset).
The app will automatically switch the audio when the chord is detected; no additional taps are required.
Disclosure
Audio routing is a system‑privileged call, so Shizuku performs the routing for this app. If you see Shizuku under Running services, the minutes shown are how long it has been running—not battery usage. Stopping Shizuku disables the switching functionality.
License
This project is licensed under the MIT License. See the LICENSE file for details.
Contributing
Feel free to open issues or submit pull requests. When contributing, keep the disclosure text up‑to‑date and respect the existing code style.
