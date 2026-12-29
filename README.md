# Estiax

Estiax is a small device for your home with an infrared LED, the same kind of
light a remote control uses. This plugin lets Claude operate it as a universal
remote, so Claude can troubleshoot and control your TV, cable or satellite box,
stereo, AV receiver or air conditioner while you watch the device and say what
happened.

Claude asks which device is misbehaving, works out its brand and model, looks
up remote-control signals for it, and tries them one at a time. It saves the
ones that work as buttons on your Estiax, and walks through the usual problems:
no picture, no sound, the wrong input, a device that will not turn on.

You need an Estiax to use this plugin. Without one, the tools have nothing to
talk to.

## What is in the plugin

- A connector to the Estiax service, which passes Claude's commands to your
  Estiax.
- A skill, `device-support`, that tells Claude when to use the Estiax and how
  to troubleshoot with it. The troubleshooting steps are in the skill. The
  Estiax service returns facts about your Estiax, not instructions.

The plugin holds only text. It has no hooks and no programs, starts nothing on
your computer and adds nothing to it.

## Use it

1. Power your Estiax. A new one opens a WiFi network named `Estiax`, the same
   name on every Estiax, with no password. Join that network with your phone,
   pick your home WiFi on the page that opens, and type its password. The page
   may close by itself once your Estiax has joined your WiFi. If no phone joins
   the `Estiax` network within five minutes it turns off, and the light blinks
   purple slowly: unplug your Estiax and plug it in again to bring it back.
   Then put the Estiax within about a metre of the device you want to control,
   with its LED pointing at the front of that device.
2. Add the plugin to Claude, then connect the Estiax connector it lists. A
   sign-in page opens.
3. On the sign-in page, press **Connect**, then press the button on your Estiax
   once when its light blinks. If the page cannot find your Estiax (you are on
   mobile data or a VPN), use a code instead. On your home WiFi, open your
   Estiax's own page, press **Show code** and press the button on your Estiax.
   Then type the eight-character code on the sign-in page.
4. Ask Claude for help. For example:
   - "Hey Esti, my stereo has no sound. Can you help?"
   - "The TV says No signal after I used the games console."
   - "Turn the living-room TV down a bit and switch it to HDMI 2."
   - "Set the bedroom air conditioner to cooling."

"Hey Esti" tells Claude that the request is for your Estiax, even when you do
not name a device. It is optional: requests without it are handled the same
way.

You can ask in your own language, and Claude answers in it. Saved remotes and
buttons still get names in Latin letters, because the Estiax tells names apart
only by those.

Infrared is one-way, so Claude cannot see your device. It sends one command and
then asks you what happened. A photo of the device's label, its screen or its
remote often saves several questions.

When Claude finishes, it gives you a link to your Estiax's own page, which
shows each saved remote as a remote control. It has the buttons that worked,
and usually more buttons from the same set of signals, which have not been
tried on your device. The page opens from a phone or computer on your home
WiFi.

## Tools

| Tool | What it does |
|---|---|
| `start_support_session` | Reports whether your Estiax is online, its saved remotes, and the link to its own page |
| `device_status` | Reports whether your Estiax is connected, its firmware version, WiFi signal and uptime |
| `find_ir_codes` | Looks up remote-control signals for a brand, device type and model |
| `get_ir_code_set` | Lists every command in one set of signals |
| `send_ir` | Makes your Estiax send one command |
| `send_raw_ir` | Makes your Estiax send a signal given as raw timings |
| `save_remote` | Saves commands as named buttons on your Estiax. Unless told not to, it also saves the other commands from the same sets of signals, untried, up to 60 buttons in all |
| `list_remotes` | Lists the saved remotes and their buttons |
| `press_button` | Sends a saved button |
| `delete_remote` | Deletes a saved remote |

## Data

The plugin itself sends nothing. Data leaves Claude only when Claude calls one
of the tools above, and it goes to the Estiax service.

**What a tool call sends to the Estiax service**

- The brand, device type and model Claude is looking up.
- The command to send: which signal, and how many times.
- The names you and Claude give to saved remotes and buttons.
- An access token from the sign-in, which is tied to one Estiax.

Your conversation and the photos or files you share with Claude are not sent to
the Estiax service. It receives only the values listed here.

**What the Estiax service sends back to Claude**

- The signals it found, and whether your Estiax sent the one Claude asked for.
- The saved remotes on your Estiax and their button names.
- The state of your Estiax: whether it is online, its id (its network hardware
  address), firmware version, WiFi signal strength, uptime, free memory, its
  address on your home network, and the link to its own page.

**What the Estiax service keeps**

- For each Estiax: its id (its network hardware address), a hash of its secret,
  its firmware version, and when it first and last connected. This is kept
  until you ask for it to be removed.
- A list of the assistants linked to each Estiax, so its own page can show
  them: the app's name, the website its sign-in returned to, and when it was
  linked.
- A salted hash of the network each Estiax is on, so the sign-in page can offer
  the Estiax that is on your network. The network address itself is not kept in
  the service's database.
- The record that links your Claude connection to your Estiax, for 30 days
  from the sign-in. Access tokens last one hour each.
- The registration of the app that signed in, for 90 days, renewed while the
  app keeps using its link.
- The internet address that sign-in tries come from, with a count of the tries
  that failed or were not confirmed, to slow down guessing. An address is
  deleted after 30 days.

The service does not keep the commands it passes on, or what Claude looked up.
There are no accounts, so the service has no name, email address or password
for you. Saved remotes are stored on the Estiax itself.

[The privacy policy](PRIVACY.md) lists how long each thing is kept, in full.

**Where else data goes**

- "Create a new remote" on your Estiax's own page works without Claude. While
  you use it, your browser sends the kind of device, brand, model, signals to
  try and remote name straight to the Estiax service, which does not keep them.
- The service passes each command to your Estiax over a connection the Estiax
  opens to it.
- To look up signals, the service reads two public databases through the
  jsDelivr CDN. Those requests come from the service, not from you, and name
  only the signal files being read: a brand, a device type and sometimes a
  model.
- The service runs on Cloudflare, which carries every request and so handles
  the IP address it comes from. Its log of each request is turned off. Errors
  in the service are logged and kept for seven days, and an entry can include
  details of the request that failed. Cloudflare also keeps a copy of each
  public signal file the service reads, for up to one day.

To stop Claude reaching your Estiax, disconnect the connector in Claude. To make
the service drop every link to your Estiax, factory-reset it by holding its
button for 10 seconds. A factory reset also removes its saved remotes and WiFi
details.

## If something does not work

- **Claude says your Estiax is offline.** Check that it is plugged in. A dim
  green light means it is ready. Purple means it is waiting to be set up on
  WiFi, blue that it is joining WiFi, and yellow that it cannot reach the
  Estiax service.
- **The device does not react.** Move the Estiax closer, within about a metre,
  and point its LED at the front of the device. Make sure nothing is in
  between.
- **The sign-in page does not find your Estiax.** Use a code: on your home
  WiFi, open your Estiax's own page, press **Show code** and press the button on
  your Estiax. A code works once and lasts 10 minutes.
- **A saved button does nothing.** Claude also saves buttons that were not
  tried on your device, and some may not work with it. Ask Claude to find
  another signal for that button.
- **You have a new router or WiFi password.** Hold the button on your Estiax
  for 5 seconds, until the light blinks purple, and let go. That forgets only
  the WiFi network. Holding it for 10 seconds is a factory reset, which also
  erases your saved remotes. This needs firmware 0.6.11 or later.
- **A device has no infrared remote.** Devices controlled only by Bluetooth,
  radio or an app cannot be reached.

## Support

For help with the plugin or your Estiax, write to the support email on the
Estiax website. The plugin's listing links to the website's privacy page, which
shows it.

## Where the remote signals come from

The Estiax service looks up signals in two public databases:

- irdb, by Simon Peter and contributors, used under permission.
- Flipper-IRDB, released under CC0.

The full credits are on the Estiax home page.

## Privacy and license

The privacy policy is in [the privacy file](PRIVACY.md). The plugin is released
under the MIT License; see [the license file](LICENSE).
