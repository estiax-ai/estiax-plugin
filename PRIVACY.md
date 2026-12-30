# Estiax privacy policy

Effective 29 December 2026.

This policy covers the Estiax plugin for Claude and the Estiax service it
connects to. The service passes commands from Claude to the Estiax device in
your home.

## In short

- There are no accounts. The service has no name, email address or password
  for you.
- The service receives the commands Claude sends to your Estiax, and what
  Claude looks up to find them. It does not receive your conversation.
- If you create a remote yourself on your Estiax's own page, the service also
  receives what you choose there.
- It keeps a small record about each Estiax, so that the right Estiax answers
  the right person.
- Cloudflare, which hosts the service, keeps a log of errors for seven days.
  The log of each request is turned off. How long everything else is kept is
  listed below.
- Nothing is sold, and nothing is used for advertising.

## What the plugin sends

The plugin is a set of text files: the address of the Estiax service and
instructions for Claude. It runs no program on your computer and sends nothing
by itself.

Through the plugin, data reaches the Estiax service only when Claude uses one
of the Estiax tools. A tool call carries:

- The brand, device type and model Claude is looking up.
- The command to send to your device: which signal, and how many times.
- The names given to saved remotes and their buttons.
- An access token from the sign-in, which is tied to one Estiax.

Your conversation with Claude, and any photos or files you share in it, are not
sent to the Estiax service. Anthropic handles your conversation under its own
privacy policy.

## What your Estiax's own page sends

Your Estiax has its own page on your home network. "Create a new remote" on
that page finds the signals for a device without Claude, and "Add buttons" in a
remote's settings adds signals to a remote you already have. While you use
either, your browser contacts the Estiax service directly and sends:

- The kind of device, the brand and the model you choose.
- Which signals to try, and which of them worked.
- The name of the remote.
- A pass that your Estiax gets from the service and gives to the page. It works
  for 15 minutes and reaches only that Estiax.

The service uses these to find the signals, have your Estiax send them and save
the remote, or the added button, on your Estiax. It does not keep them, apart from a hash of the
pass.

## What the service sends back to Claude

- The signals it found, and whether your Estiax sent the one Claude asked for.
- The saved remotes on your Estiax and their button names, with what you set
  for them on your Estiax's page: labels, an icon, how buttons are drawn and
  which are hidden.
- The state of your Estiax: whether it is online, its id, firmware version,
  WiFi signal strength, uptime, free memory, its address on your home network,
  and the link to its own page.

This becomes part of your conversation with Claude.

## What the Estiax service keeps

About each Estiax:

- Its id, which is its network hardware (MAC) address.
- A hash of the secret the Estiax uses to prove it is that device. The secret
  itself is not kept.
- Its firmware version, and when it first and last connected.
- How a firmware update is going, as your Estiax reports it: the version, the
  progress, and whether it installs updates by itself. The service holds this
  only while your Estiax is connected.
- A salted hash of the network it is on. The sign-in page uses this to offer
  the Estiax that is on the same network as you. The network address itself is
  not kept in the service's database.
- A list of the assistants linked to it, for "Connected devices" on your
  Estiax's own page: the name each app gives itself, the website its sign-in
  returned to, and when it was linked. The service also remembers for a short
  time which links you removed there.
- A hash of each pass it gave your Estiax for "Create a new remote" and "Add buttons".
- A hash of each pass it gave the Support page of the Estiax website for your
  Estiax.

About signing in:

- The record that links your Claude connection to your Estiax, which the
  sign-in system needs so that your access keeps working.
- The code your Estiax shows for signing in, as a hash. A code lasts 10 minutes
  and works once.
- The internet (IP) address that sign-in tries come from, with a count of the
  tries that failed or were not confirmed. This slows down guessing. An address
  is deleted after 30 days.
- The registration of the app that signed in. For Claude that is the app's
  name and the addresses it may return to after a sign-in. It describes the
  app, not you.

The sign-in page also puts one cookie in your browser. It holds a random value
that ties the sign-in to the browser it was started in, so that it cannot be
finished from another one. It holds nothing about you, and only the sign-in
page uses it. It is removed when you finish or cancel the sign-in, and expires
after 10 minutes otherwise. The service sets no other cookie.

The Estiax website has a menu option, "My Estiax". When you press it
and then press the button on your Estiax, your Estiax tells the service its
address on your home network, and the service passes that address to the page,
which shows it as a link. To pair the two, the service looks at the internet
(IP) address each one comes from. It holds the home-network address in memory
for one minute at most and stores neither address: not in its database, and not
in a log of its own.

The Estiax website also has a Support page, for updating your Estiax. It finds
your Estiax the same way: you press "Find my Estiax" there and then the button
on your Estiax. The service then also gives that page a pass for your Estiax.
It works for 15 minutes and reaches only that Estiax. With it the page asks the
service which firmware version your Estiax has and how an update is going, and
it can tell your Estiax to update now, or to start or stop installing updates
by itself. That choice is stored on your Estiax. Your Estiax downloads its
updates from the service, and the Support page offers the same file for you to
download. The service keeps no record of who downloaded it.

The service does not keep the commands it passes on, or what Claude looked up.
Saved remotes are stored on the Estiax itself, not on the service. So are your
WiFi password, the PIN if you set one, and the list of browsers that opened the
Estiax's page. The Estiax never sends those three to the service.

## How long it is kept

| What | How long |
|---|---|
| The commands Claude sends, what it looks up, and what you choose in "Create a new remote" and "Add buttons" | Not kept by the service. They are passed on to your Estiax or to the signal databases. |
| Cloudflare's log of errors in the service | Seven days. |
| Cloudflare's copy of a public signal file the service has read | Up to one day. The copy is kept by file, not by person. |
| The IP address of sign-in tries, with its count | 30 days after the last try counted from that address. A cleanup runs every hour. |
| The link between your Claude connection and your Estiax | 30 days from the sign-in. After that you sign in again. A factory reset removes it sooner. |
| The list of linked assistants for your Estiax's own page | Until the list is next read, when links that have ended are left out, or until a factory reset. It is read when "Connected devices" is used on your Estiax's page. |
| The hash of a pass for "Create a new remote" and "Add buttons" | The pass works for 15 minutes. Its hash is deleted when a later pass replaces it, when your Estiax's page is locked for everyone, or on a factory reset. |
| Access tokens | One hour each. The app gets a new one by itself while the link lasts. |
| The registration of the app that signed in | 90 days, renewed while the app keeps using its link. For an app that publishes these details itself, the service keeps a copy of them for up to seven days instead. |
| A sign-in that is under way | 10 minutes. |
| The sign-in cookie in your browser | Until you finish or cancel the sign-in, and 10 minutes at most. |
| The hash of a pass for the Support page | The pass works for 15 minutes. Its hash is deleted when a later pass replaces it, or on a factory reset. |
| How a firmware update is going | Held while your Estiax is connected. Each report replaces the one before. |
| The address your Estiax gives when you use "My Estiax" | Not stored. The service holds it in memory until the page you pressed it on has it, for one minute at most. |
| The hash of a sign-in code | The code works for 10 minutes. Its hash is deleted when the code is used, when a new code is next given out, or on a factory reset. |
| The record of each Estiax: its id, the hash of its secret, its firmware version, when it first and last connected, and the hash of its network | Until you ask for it to be removed. It is not deleted automatically, and a factory reset does not delete it. The network hash is replaced each time the Estiax connects. |

## Who else handles the data

- **Cloudflare** hosts the service and its database, and carries every request
  to it, so it handles the IP address each request comes from. Its log of each
  request is turned off for the service. Errors in the service are logged and
  kept for seven days. An entry can include details of the request that failed.

  Requests come from five places: the computer that sends Claude's tool calls,
  your browser when you sign in, your browser when you use "My Estiax" or the
  Support page on the Estiax website, your browser when you use "Create a new remote" or "Add buttons" on your
  Estiax's own page, and your Estiax.

  Cloudflare also keeps a copy of each public signal file the service reads,
  for up to one day, so that the file need not be fetched again.
- **jsDelivr.** To find remote-control signals, the service reads two public
  databases through the jsDelivr CDN. Those requests come from the service,
  not from you. They name only the signal files being read: a brand, a device
  type and sometimes a model.

The data is not shared with anyone else, and it is not sold.

## Reviewer access

People who review the plugin for a directory can be given a reviewer code. It
opens a simulated Estiax in place of a real one, which sends no infrared.

- For a simulated Estiax the service itself holds the sample remotes and any
  remotes the reviewer saves. It deletes them after about 30 minutes without
  use.
- A reviewer's link lasts seven days.
- The service keeps one number: how many reviewer sign-ins were made that day.
  It says nothing about who signed in, and it is replaced when a reviewer signs
  in on a later day.
- Cloudflare's log of errors covers these requests in the same way, for seven
  days.

## What the data is used for

Only to run the service: to pass commands to the right Estiax, to let you sign
in, to show you the link to your Estiax's own page, to let you create remotes
and see the linked assistants on that page, and to keep other people from
linking to an Estiax that is not theirs.

## Your choices

- **Disconnect.** Disconnecting the Estiax connector in Claude stops Claude
  from reaching your Estiax. The service's record of the link is deleted 30
  days after the sign-in at the latest. The list for your Estiax's own page can
  name the assistant until that list is next read.
- **Remove an assistant.** "Connected devices" on your Estiax's own page lists
  the linked assistants. "Remove" ends the link of one of them. It can take up
  to a minute to work everywhere.
- **Factory reset.** Holding the button on your Estiax for 10 seconds removes
  its saved remotes and WiFi details, and makes the service drop every link
  between an assistant and that Estiax.
- **Ask for removal.** To have the service's record of your Estiax removed, or
  to ask what it holds, write to the support email on the Estiax website's
  privacy page. Give the name your Estiax shows, such as "Estiax-1A2B", so
  the right record can be found.

## Children

Estiax is not directed at children, and the service does not knowingly collect
personal information from them.

## Changes

Changes to this policy are published in this file. The date at the top shows
when it last changed, and the file's history on GitHub shows what changed.

## Contact

Questions about this policy, and requests about your data: write to the
support email on the Estiax website's privacy page. The plugin's listing links
to that page.

If you write to that address, Estiax receives your email address and whatever
you put in the message, and uses them to answer you.
