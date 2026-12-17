XyrOS v3.1 - bare-metal OS for Raspberry Pi Zero WH
Copy ALL files and folders (including overlays/ and firmware/) to the
root of a FAT32 SD card. Keep XYROS.CFG / TERMINAL.TXT / PAINTn.RAW
to keep your settings and paintings.
New in v3.1 (salinewin.exe simulator):
- New in the App Store: salinewin.exe, a harmless GDI
  effect simulator like the old Salinewin chaos: flashing
  inverted colours, RGB shifts, screen melt/waves,
  tunnel/zoom, icon/cursor trails, bouncing balls, sine
  curves, glitch slices, fake error boxes, screen shake.
  Stages escalate and loop. It is ONLY a simulation:
  no files are deleted or changed, no settings, no
  network, nothing is saved.
- Epilepsy warning first (Cancel is the safe choice),
  then a fake administrator prompt - no password is
  asked for or needed. No = back to the desktop.
- Hold Esc any time to exit instantly, or reboot -
  everything is normal again.
- Mouse, XyrDrop + Flight Radar unchanged from v3.
New in v3 (bug fix from the v2.9 hardware test):
- XyrDrop download fixed for real: tapping a file on the
  phone no longer shows an empty "Not shared." page. The
  file name was corrupted inside XyrOS before the safety
  check; now it arrives exactly as listed. APPS folder
  files download too; spaces/umlauts in names work.
  Refused (system/secret) files explain why and link
  back to the list; the app shows the exact refused name.
- Mouse + Flight Radar unchanged from v2.9 (both good).
New in v2.9 (bug fixes from the v2.8 hardware test):
- XyrDrop fixed: phone downloads/uploads work again
  (faster server start, no lost connections, correct
  file links, last transfer shown in the app).
- Mouse lag fixed: widgets/apps no longer redraw the
  whole desktop several times per second; only changed
  areas are repainted. Task Manager shows FPS.
- Flight Radar fixed: shows the real error (HTTP/TLS/
  timeout) and automatically tries the backup API.
New in v2.8 (9 new features):
- XyrDrop: send files phone/PC <-> Pi over home Wi-Fi.
  Open XyrDrop, tap Start, scan the QR code (or type the
  address + PIN). Only while ON; secrets/system files are
  never shared; uploads max 8 MB, never overwrite system.
- Flight Radar: live planes near a place (lat/lon or
  Berlin/Dortmund buttons), callsign/altitude/speed/
  heading/distance + radar map. Data: adsb.fi
  (https://adsb.fi/), fallback adsb.lol. Needs internet.
- XyrStudio: write your own .xapp apps with syntax
  colours, templates (Hello/Dice/Counter/Todo), Open,
  Save, Save as, Run in the safe .xapp sandbox.
  Unsaved-changes warning on close.
- Screenshot: Print Screen (or F12) key, Quick Settings
  or Gallery button. PNG saved on SD (SHOTn.PNG).
  Gallery: view/delete screenshots + photos, set one
  as wallpaper (theme "My Photo", stays after reboot).
- Quick Settings + notifications: tap the clock/Wi-Fi
  area in the taskbar. Wi-Fi, weather, volume, lock,
  screenshot, widgets, reboot/shutdown, notification
  list with Clear all. Red badge = new notifications.
- Calendar + timer + alarm: month view, add/delete
  events (CALENDAR.TXT on SD), countdown timer, visual
  alarm + notification, next event on lockscreen and
  in the desktop widget.
- Window snapping: drag a window to the left/right
  screen edge = half screen; drag away or maximize
  button restores. Alt-Tab switches open apps.
- Desktop widgets: clock, weather, CPU/RAM, sticky
  note (tap to type), next event. Drag to move,
  on/off in Quick Settings or right-click desktop.
- XyrChat: chat with other XyrOS devices in the same
  Wi-Fi, no account/internet. Auto-discovery + direct
  IP fallback, notification on new message.
- Update log FIXED: Settings > Update > Download or
  Install now really shows the scrollable changelog
  of the new version first (What's new button too).
  If the log cannot load, installing still works.
- Updates install new files too (docs, templates,
  examples), not only kernel.img/config.txt. Your
  settings, notes, paintings, calendar, AI.TXT and
  WIFI.TXT are never overwritten.
New in v2.7:
- Small redesign, better Settings (dark sidebar).
- Cursor bug fixed: no small lines above the cursor.
- Clock app shows weather + date (tap weather = refresh).
- Lockscreen: first only background + time + date;
  click (or press a key), then password is asked.
- Terminal is back on desktop/Start/App Store with
  332 commands: echo, color, app, time, set, update
  and 326 more. Type help, help 2, ... or help echo.
- Fullscreen: config.txt forces overscan 0 + DMT
  1024x768, so no black bars top/bottom.
- AI Chat STOP button force-stops a running answer.
- Paintings are NOT sent to the AI anymore (real
  JPG/PNG photos from SD still work).
- New desktop app PNG Converter: PAINTn.RAW -> PNG
  (920x680) saved on the SD card.
- Files viewer: type badges, scrollable text preview
  (buttons + mouse wheel).
New in v2.6:
- Install shows the complete update log first.
- New app icons, more right-click menus (desktop/apps/
  files/taskbar/windows), Start menu with username,
  Settings and weather, taskbar with date/volume/CPU/
  weather; Wi-Fi icon click switches network.
- Snake NPC mode: 2-3 bots, 5 foods at once. Flappy
  removed, new 2D Plane game.
- Notes Save button; Paint/Notes warn on close if unsaved.
- API key is never shown anywhere (only dots).
- Storage shows card size vs FAT32 partition (500 MB
  was only the partition on a 64 GB card).
- Browser bookmarks bar.
- App Store: Cursor Studio - draw your own mouse cursor
  (undo/redo, reset original, saved on SD until reset).
- Paint: 14 colours (saved in picture), ruler, undo/redo.
- AI Chat: Photo button attaches JPG/PNG/BMP/GIF/WebP
  from SD/downloads or a Paint picture (vision models;
  clear message if provider/key/Wi-Fi cannot do it).
New in v2.5:
- AI Chat much faster: answers now STREAM in live (first
  words appear while the AI is still writing), shorter
  system prompt, answer length setting in Settings > AI
  Chat (150/300/600/1000 tokens, default 300; or
  max_tokens= in AI.TXT). "AI is thinking..." status with
  animated dots until the first word arrives.
- Settings > Layout: taskbar bottom/top, desktop icon
  size small/normal/large, icons as grid or list, window
  corners round/soft/square. Saved in XYROS.CFG, applies
  immediately.
- German letters work: ä ö ü Ä Ö Ü ß (plus § ° €) render
  in the font and type with the German keyboard layout
  (Settings > Keyboard) in Notes, AI Chat, Browser and
  search. Browser pages and AI answers keep real umlauts
  instead of transliterating them.
- New mouse cursor: sleeker arrow, white-to-gray gradient,
  soft shadow, still pre-rendered sprites (no lag).
- New wallpaper theme "Mountain Lake" (Settings >
  Display): a real photo, embedded in the kernel.
- Browser: back/forward/reload buttons with history,
  loading progress bar, italic/mono text, h3-h6 headings,
  CSS font-style/font-size, faster image scaling.
New in v2.4: anti-lag overhaul (everything lagged, not
just the mouse).
- GUI loop pacing: input polled every ~1 ms, scheduler
  yield at most every 6 ms (was: yield on every loop while
  active, so WLAN/net/SSH tasks ran per mouse poll; idle
  slept up to 10 ms on the 100 Hz tick).
- Desktop-layer cache: background + icons + desk files +
  taskbar rendered once and restored with row copies;
  only windows/start/overlays draw live. Clock, search
  text and hover are overlays, so they never invalidate it.
- Faster drawing: icon scale map (no per-pixel division),
  row-inset rounded rects, span circles/lines, window
  shadow strips instead of full-area alpha, game interior
  fast path throttled to ~60/s, redraw coalescing 12 ms
  instead of 33 ms, auto-update check delayed 25 s after
  boot so TLS does not freeze the fresh desktop.
New in v2.3:
- AI Chat Groq fix: default model llama-3.1-8b-instant
  (llama-3.3-70b-versatile gave HTTP 404 "no access" on a
  free account). On HTTP 404 XyrOS automatically tries the
  next models in its list before giving up with a clear
  error. A model= in AI.TXT is still tried first.
- Clock/NTP fix: the last known time is saved on the SD
  card (last_unix in XYROS.CFG) and seeds the clock at
  boot, so Update/HTTPS/AI work while NTP is still pending
  instead of "Clock not synced yet (NTP)". NTP now retries
  quickly (10 s, 20 s, ...) rotating through several
  servers, and Check for updates kicks an immediate retry.
  Settings > Time shows NTP synced vs saved time.
Flicker note: if the screen still flickers on v2.1, deleting
hdmi_drive=2 alone is not enough - the v2.1 kernel rewrites
it into config.txt at every boot. Copy kernel.img AND
config.txt from this ZIP to the SD card once; v2.3 strips
hdmi_drive for good and never initialises HDMI sound at
boot (only on Test beep/melody).
New in v2.2: flicker fix (hdmi_drive removed from config.txt, redraw guard).
New in v2.1:
- SSH over Wi-Fi with real login: ssh xyros@<Pi-IP> (password =
  your XyrOS login password, or xyros if none set). curve25519,
  Ed25519 host key (saved on SD), AES-128-CTR + HMAC-SHA256.
- Bluetooth tab removed from Settings.
- HDMI sound driver: Settings > Sound > Test beep / melody
  (sound goes to monitor/TV speakers over HDMI).
- Windows-style taskbar: Start button + search box (type to
  search apps), running apps with logo + label, clock right.
- Desktop icons are logo-only now (no tile background), like
  Windows. Task Manager has a new dark performance design.
- AI Chat app: enter YOUR OWN API key in Settings > AI Chat
  or in AI.TXT on the SD card (provider=groq / gemini /
  openrouter / openai, api_key=..., optional model=).
  No key is built in. Without a key it answers simple
  questions offline. Chat history is saved on the SD card
  (AI_CHAT.TXT), reloaded at boot, Clear button in the app.
- Graphical browser fix: chunked pages (DuckDuckGo etc.) are
  decoded correctly now, result links open the real page.
- Anti-lag: dragging skips off-screen windows, faster drag
  redraw, games redraw only their window.

New in v2:
- Anti-lag: cached static background, dirty-rectangle redraw
  and present while dragging windows/icons (only the changed
  area is repainted and copied to the screen), division-free
  alpha blending, single window shadow, 64-bit framebuffer
  copies, and adaptive GUI sleep (yield while the mouse is
  active instead of sleeping up to a 10 ms timer tick).

New in v1.9:
- Task Manager icon like Michi's picture: black rounded
  square, three blue bars, cyan pulse line (desktop, dock,
  Start menu, App Store, Task Manager list).
- Mouse cursor like Michi's picture: simple light-gray arrow
  with a thick black outline and rounded corners - no
  gradient, no hover ring.

New in v1.8:
- Complete taskbar redesign: centered floating dock (macOS
  style) with Start logo button, running-app icon tiles
  (dot = running, glow = focused, dimmed = minimized),
  separators and Wi-Fi + clock on the right. The Start menu
  opens above the dock.
- Mouse lag fix, round two: no vsync wait blocking the GUI
  loop, hovering no longer redraws the whole desktop,
  dragging redraws the scene at most every 16 ms while the
  cursor itself moves every loop, faster present/span
  copies, cached wallpaper gradients, 1 ms mouse poll.
- Glitch effect removed: quitting a system process goes
  straight to the bluescreen. Quitting the RAM manager
  still warns "running low on memory", closes apps one by
  one, then bluescreens - without the buggy glitch screen.

New in v1.7:
- Same as the final v1.6, re-released as v1.7 so the online update
  installs cleanly (fixes "size mismatch" from in-place v1.6 uploads).

New in v1.6:
- Mouse fix: cursor is a pre-rendered sprite, events are
  coalesced and polled faster - no flicker, lag or trailing.
- App icons: Lucide icon pack (lucide.dev, ISC License,
  Copyright Lucide Icons and Contributors), clean flat
  line icons instead of glossy tiles.
- Settings > Credits page: icons, Wi-Fi/Bluetooth drivers,
  Circle, wpa_supplicant, Mbed TLS, stb_image, DejaVu, FatFs.
- Modern mouse cursor: smooth anti-aliased arrow with gradient
  fill, soft shadow, accent colour while pressed and a cyan
  ring when hovering over clickable things.
- Much cooler app icons: two-colour diagonal glass tiles with
  gloss, inner rim, detailed glyphs (clock ticks, compass
  needle, pencil, apple leaf, photo in Files, sparkles) and a
  hover glow on the desktop.
- No animated backgrounds any more: Waterfall, Snow, waves,
  aurora, sunset and forest are beautiful static art now, so
  the desktop never lags.
- More modern UI: gradient window title bars with accent line,
  focus ring, double soft shadows, Start button hover.
- No rainbow splash at boot: config.txt sets disable_splash=1.
  The online update replaces config.txt too (your other lines
  are kept, the old file is saved as CONFIG.OLD), and the new
  kernel also fixes config.txt on its first boot - so no
  manual copying, the splash is gone from the next boot on.
- Task Manager: new "RAM / Memory manager" system process.
  Quitting any system process first makes the screen glitch
  and bug out, then crashes. Quitting the RAM manager warns
  "XyrOS is running low on memory" for every open app, closes
  them one by one, glitches, then bluescreens.
- Bluescreen is more serious now: professional layout with a
  real stop code per process (e.g. MEMORY_MANAGER_TERMINATED,
  KERNEL_PROCESS_TERMINATED) - still with a small wink.
- Update server URL is locked to the official XyrOS-Updates
  repo: read-only in Settings, saved custom URLs are ignored.
- Version numbers are two-part from now on: this is v1.7.

New in v1.5.3:
- Material-style app icons (gradient tiles, gloss) and a proper
  Wi-Fi fan icon in the taskbar/Settings.
- Animated wallpapers: Waterfall and Snow themes added, plus
  waves, aurora, sunset clouds, forest fireflies and drifting
  stars on the other themes (animates only while the desktop
  is visible, so games never lag).
- Anti-lag games: Flappy/Snake/Breakout/Blocks redraw only
  their window, not the whole desktop, every tick.
- Files/Desktop cleanup: macOS "._" files, dotfiles, folders
  and duplicates are hidden; duplicate/useless .xapp entries
  removed (Counter + Quiz stay).
- Task Manager: Apps tab with a visible Close button on every
  row, plus a Processes tab listing XyrOS system processes
  (Kernel, GUI, WLAN, Bluetooth, SSH, Remote, Browser, USB,
  Storage, Update) with CPU/RAM. Quitting a system process
  warns that XyrOS may crash or become useless (Confirm/Cancel).
- Settings > Storage numbers fixed (exact cluster maths).
- Cooler glass taskbar: gradient, accent line, icon buttons,
  Wi-Fi + clock pill.

New in v1.5.2:
- Text-overflow fix (same version, rebuilt): long text in apps
  is now wrapped or shortened with "..." and clipped to its
  window, so nothing runs off the screen any more (Settings,
  Browser, App Store, Task Manager, dialogs).
- Bluetooth freeze fix: opening Settings > Bluetooth can no
  longer freeze the desktop. Every Bluetooth wait yields to
  the scheduler, has a short timeout, and can be cancelled
  by switching tab; a 45 s watchdog aborts a stuck scan.
  Scan phases are shorter (4 s BLE + 4 s classic).

New in v1.5.1:
- Task Manager is back: visible on the desktop, in the Start
  menu and via Settings > About > System tools.
- Settings > User: change your login password (old password
  required) or create one if you have none yet; Remove deletes
  it (old password required). If a password is set, the login
  screen asks for it at every start.
- Setup wizard and login no longer lag: fast wallpaper
  gradient and only the card is drawn while typing.
- Caps Lock works: press the Caps Lock key to switch between
  small and BIG letters (red CAPS indicator in the taskbar,
  setup/login and Settings > User/Keyboard). Caps+Shift gives
  small letters again.
- System files are hidden: WIFI.TXT, XYROS.CFG, README,
  kernel.img and other boot/config files no longer appear on
  the desktop or in the Files app. Your files (notes,
  paintings, downloads, .xapp apps) still show.

New in v1.5.0:
- Smoother graphics: anti-aliased rounded corners, circles,
  window shadows, dithered wallpaper gradients (6 themes) and
  a 3x supersampled logo on the boot screen, desktop and in
  About - much less pixelated. Resolution stays 1024x768.
- First-boot setup wizard: pick your username, a background
  theme and an optional password (stored only as a hash;
  if you set one, XyrOS asks for it at every boot - there is
  no reset, so do not forget it!). The wizard also runs once
  after updating to v1.5.0.
- Windows can be minimized (yellow button / click the taskbar
  button) and maximized/restored (green button).
- Right-click menu: on the desktop (change theme, refresh,
  Settings, new note, new painting, About), on app icons
  (open, minimize/restore, close) and on desktop files
  (open, delete with confirmation).
- Browser search: type words in the address bar and XyrOS
  searches with DuckDuckGo; addresses still open directly.
- Cleaner desktop: system apps (Terminal, About, XApp runner)
  are hidden from desktop and Start menu; open them via
  Settings > About > System tools. (Task Manager visible
  again since v1.5.1.)
- New Start menu with your name, clock, app grid and
  Reboot/Shutdown buttons.
- App Store: scrollable, with the new games, DuckDuckGo,
  Wikipedia and new Counter/Quiz .xapp apps.
- 4 new games: Blocks (falling blocks), Breakout, Mines
  (minesweeper) and Flappy. Snake now wraps through walls.
- Wi-Fi, Bluetooth and Update tabs start scanning/checking
  automatically when you open them - no button press needed.
- Bluetooth discovery is more reliable (active BLE scan with
  names, Classic name lookup, retry scan, longer chip
  start-up). Still discovery only: no pairing yet.

New in v1.4.9:
- Graphical browser: websites now render with colors and
  backgrounds (style="", bgcolor, <font color> and simple
  <style> rules), big headings, bold text, blue underlined
  links you can tap directly in the page, bullet/numbered
  lists, simple tables and horizontal rules.
- Images in pages: PNG, JPEG and BMP are downloaded and shown
  scaled to the window (max 8 images, 512 KiB each) via
  stb_image by Sean Barrett (public domain, credit in About).
  HTTP and HTTPS both work for pages and images; downloads
  are unchanged. Scroll with the mouse wheel or the ^/v
  buttons; a scrollbar shows your position.

New in v1.4.8:
- Wi-Fi via text file: edit WIFI.TXT in the SD card root on a
  computer (ssid=YourNetwork / password=YourPassword), put
  the card back in the Pi and boot. XyrOS reads it, connects
  automatically, saves it to XYROS.CFG + wpa_supplicant.conf,
  and Settings > Wi-Fi shows "Loaded from WIFI.TXT".
  "SSID:" / "Password:" variants, comments (#), CRLF and
  spaces around the values are accepted. The empty template
  in the ZIP changes nothing until you fill it in.

New in v1.4.7:
- Settings > Wi-Fi shows scanned networks nearby (strongest
  first, signal % + locked/open). Tap Scan, tap your network
  to fill the SSID, type the password, Connect. Manual SSID
  typing still works.
- The password is shown while typing (Show/Hide button), so
  typing mistakes are easy to spot.
- Clear Wi-Fi errors: wrong password vs network not found vs
  timeout vs password too short (WPA needs 8+ characters).
- Retrying with a corrected password or another network works
  without reboot (dynamic join in wpa_supplicant).
- Delivered as online update only (no ZIP).

New in v1.4.6:
- Task Manager shows CPU usage % (idle-loop measured) and RAM
  used / free / total with bars.
- Clean desktop at boot: no apps open automatically.
- Settings > Update shows a version list (versions.txt in the
  XyrOS-Updates repo): pick any version (1.4.6 / 1.4.5 / 1.4.4)
  to download and install, incl. downgrade/reinstall.
- Auto-update toggle: if ON and a newer version is available,
  shutting down or rebooting first installs it with a spinning
  "Update is being installed..." screen. Do not unplug meanwhile.
- Delivered as online update only (no ZIP).

New in v1.4.5:
- Desktop app icons can be dragged anywhere (click still opens
  the app); positions are saved in XYROS.CFG.
- Settings > Storage shows SD card total / used / free space
  with a usage bar, plus RAM size.
- New Task Manager app: running apps with Close buttons,
  uptime, RAM, SD free space, Wi-Fi/IP and service status.
- This version is delivered as an online update only
  (Settings > Update) to test the update function.

New in v1.4.4:
- Settings > Update now points at the official update repo by
  default: github.com/mz9235478-afk/XyrOS-Updates (update.txt).
  Updates can be hosted as base64 text (encoding=base64 in the
  manifest, url=.../kernel.img.b64): XyrOS downloads KERNEL.B64,
  stream-decodes it to KERNEL.NEW and verifies size + FNV-1a of
  the decoded binary before installing. Raw binary kernels
  (no encoding line) still work as before.

New in v1.4.3:
- Cooler boot screen: logo, scrolling kernel-style boot log with
  timestamps and ~100 lines (CPU, display, USB, storage, WLAN,
  TLS/HTTPS, Bluetooth, SSH, apps, services), progress bar with
  percent. Boot takes about 15 seconds, always in full - it
  cannot be skipped.

- .xapp script apps: plain-text apps friends can make and
  share safely (no real code). Double-click a .xapp desktop
  icon to run it; install Hello/Dice/Todo from the App Store
  or copy APPS/*.XAPP from this zip to the SD card. Guide:
  XAPP-README.txt in this zip.
- Settings > Update: check for updates from a manifest URL
  (update_url in XYROS.CFG, placeholder by default - set your
  own server, e.g. a GitHub raw file). Manifest format:
    version=1.4.4
    url=https://your-server/kernel.img
    size=1234567
    fnv1a=deadbeef
    notes=What is new
  fnv1a is the FNV-1a 32-bit checksum of kernel.img in hex.
  The new kernel downloads to KERNEL.NEW, size + checksum are
  verified, the old kernel is kept as KERNEL.OLD, then you
  reboot. A failed download changes nothing.

New in v1.4.2:
- Paint File menu: File > Save writes the picture to the SD card
  as PAINT1.RAW, PAINT2.RAW, ... and it appears as a picture icon
  (with mini preview) on the desktop; its position is auto-saved
  in XYROS.CFG. File > Save as new always makes a fresh copy,
  File > New / Clear canvas start over.
- Paint starts BLANK every time it is opened: closing Paint
  discards the canvas, reopening gives a fresh white canvas.
  Nothing is auto-saved behind your back anymore.
- Double-click a picture icon on the desktop to open it in Paint
  again; then File > Save overwrites that file, Save as new
  keeps the original and writes a new PAINTn.RAW. Single click
  selects an icon, dragging moves it (position auto-saved).
  Double-click also opens downloaded files (Files preview).
- Files app lists PAINTn.RAW paintings; tapping one opens it in
  Paint. An old PAINT.RAW from earlier versions shows up as a
  desktop picture icon too and can be opened the same way.

New in v1.4.1:
- HTTPS works (browser + downloads): TLS 1.2 via Mbed TLS, SNI,
  certificate verification against 8 bundled root CAs (Let's
  Encrypt, DigiCert, Google, Amazon, GlobalSign, USERTrust).
  Sites whose CA is not in that small bundle will show an honest
  "not trusted" error - no silent unverified fallback. HTTPS
  needs the NTP clock, so connect Wi-Fi and wait a few seconds
  after boot before the first https:// page. Default browser
  address is now https://example.com/. http:// still works and
  redirects (incl. http -> https) are followed.
- Bluetooth discovery: Settings > Bluetooth > Scan loads the
  Broadcom patchram firmware and lists nearby BLE + classic
  devices with name/address/RSSI. Discovery ONLY: pairing,
  connecting, keyboards/mice and audio do not work yet. First
  scan takes some seconds (firmware download). Starting a scan
  turns off the serial debug log (the UART moves to the BT chip).
  Not yet tested on real hardware - please report what it shows.
- SSH stage 1: port 22 answers with the SSH version string and
  exchanges KEXINIT, then disconnects with an honest message.
  There is NO SSH login yet (no key exchange/auth). The plain
  TCP remote terminal on port 2323 is unchanged (NOT SSH, no
  encryption, no password, LAN only). Settings > Remote shows
  both statuses.
- Credits: Mbed TLS (Apache-2.0) added in About; Bluetooth
  firmware is Broadcom's, shipped unchanged with its licence
  file in firmware/ (only for Broadcom chips).

New in v1.4.0:
- Saved Wi-Fi: SSID+password are saved (XYROS.CFG + wpa_supplicant.conf,
  PLAIN TEXT on SD) and XyrOS auto-connects on boot in a background
  task; desktop starts immediately either way. NTP live clock after
  connect, taskbar/Clock tick every second.
- More apps: Calculator, Notes (NOTES.TXT auto-saved), Clock with
  stopwatch, Files (SD list + text preview), Snake, App Store.
- App Store: built-in apps open directly; downloadable text/web apps
  install via HTTP into SD:/APPS/. No native code install (honest).
- Downloads: Browser Download button saves page to SD:/DOWNLOAD.HTM
  with progress. Downloaded files appear as draggable desktop icons;
  positions auto-saved in XYROS.CFG. Everything auto-saves debounced.
- Terminal really works: help, ls, cat, echo, clear, date, ip, wifi,
  ping <host> (real ICMP), apps, version, reboot, shutdown.
- Remote terminal: plain TCP port 2323, auto-starts after Wi-Fi.
  This is NOT SSH: no encryption, no password, LAN only. Real SSH
  needs crypto libraries that are not in the Circle tree yet.
- HTTPS: still not supported (no TLS library in tree); browser and
  downloads are HTTP only and say so honestly.
- Bluetooth: not working yet. Circle has no Bluetooth stack for the
  BCM43438 in this tree; Settings > Bluetooth explains, no fake pairing.
- Performance/stability: heap back buffer + vsync, dirty/coalesced
  redraws, snake/clock ticks gated, bounded network tasks. A little
  lag is possible on Pi Zero WH, desktop stays responsive.

IMPORTANT for USB keyboard/mouse: the overlays folder and the dtoverlay
line in config.txt force the USB port into host mode. Plug hub,
keyboard and mouse in before powering on (hotplug also works).

New in v1.3.0:
- Flicker fix done properly: double buffering is back, but the
  3 MB back buffer is now allocated from the heap at runtime.
  In v1.2.0-v1.2.2 it was a static array, which pushed BSS past
  Circle's 2 MB kernel limit (0x208000) into the stacks/page
  table - that was the rainbow-splash crash. BSS end is now
  0x1586CC, well inside the limit. Full-frame presents wait for
  vertical sync; Paint dots and the clock present only their
  small area. If heap allocation ever fails, XyrOS falls back
  to direct drawing like v1.1.8/v1.2.3.
- WLAN and Light Browser are back (see v1.2.0 notes below),
  lazily started only when you tap Connect / Go, so a WLAN
  failure cannot break boot, desktop, USB or mouse.

New in v1.2.0:
- No more flicker: the desktop is drawn into a RAM back buffer and
  presented to the screen in one pass (double buffering). Dragging
  windows, opening apps and painting are flicker-free; Paint dots
  and the clock update only their small screen area; the cursor is
  composited directly without redrawing the scene.
- Real WLAN: Settings > Wi-Fi, type your network name (SSID) and
  password, tap Connect. XyrOS writes wpa_supplicant.conf (country
  DE, WPA2) to the SD card and starts the Circle WLAN driver
  (BCM4343, firmware/ folder required), wpa_supplicant and the
  TCP/IP stack with DHCP in background tasks. Status and IP address
  are shown in Settings; the taskbar Wi-Fi symbol turns green.
  After connecting, the clock syncs via NTP (CET, UTC+1).
  Note: there is no scan list (Circle's supplicant scans internally
  but offers no list API), so type the SSID exactly. Joining a
  different network after a successful start needs a reboot.
  The Wi-Fi password is stored in wpa_supplicant.conf on the SD card.
- Light Browser app (desktop icon / Start menu): address bar, Go
  button, renders simple HTTP pages as text with a tappable link
  list, scroll with mouse wheel or the v/^ buttons. HTTPS is NOT
  supported yet (no TLS library in Circle) and shows an honest
  error; try http://example.com/ first.
- USB diagnostics box removed from the desktop (summary now in
  Settings > About, details in the boot log).
- Start menu has Reboot and Shutdown. Both save settings, Paint
  and terminal first. Shutdown halts the CPU and shows "Safe to
  unplug the power now" (Pi Zero has no true power-off).
- Mouse fix from v1.1.8 kept (direct event ring, Razer works),
  German keyboard layout option kept.

Desktop runs on the Circle bare-metal framework. Circle provides
USB host, WLAN, TCP/IP, scheduler, framebuffer and SD/FatFs storage;
the XyrOS desktop, logo, icons, settings, terminal, paint, browser
UI and saved files are original XyrOS code. Boot screen stays a
random 7-10 s. English UI.
Licenses: Circle by R. Stange (GPLv3, full text in the project
third_party/circle/LICENSE), Mbed TLS 3.6.8 (Apache-2.0),
ether4330 Plan 9 derived (GPLv2), wpa_supplicant by J. Malinen
(BSD), FatFs (BSD-style), DejaVu fonts (free license), Broadcom
Bluetooth firmware (firmware/LICENCE.broadcom_bcm43xx, unchanged,
for Broadcom chips only). Credit also in the About window.
