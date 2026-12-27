# Estiax privacy policy

Effective 27 December 2026.

This policy covers the Estiax plugin for Claude and the Estiax service it
connects to. The service passes commands from Claude to the Estiax device in
your home.

## In short

- There are no accounts. The service has no name, email address or password
  for you.
- The service receives the commands Claude sends to your Estiax, and what
  Claude looks up to find them. It does not receive your conversation.
- It keeps a small record about each Estiax, so that the right Estiax answers
  the right person.
- Cloudflare, which hosts the service, keeps a log of each request for seven
  days. How long everything else is kept is listed below.
- Nothing is sold, and nothing is used for advertising.

## What the plugin sends

The plugin is a set of text files: the address of the Estiax service and
instructions for Claude. It runs no program on your computer and sends nothing
by itself.

Data reaches the Estiax service only when Claude uses one of the Estiax tools.
A tool call carries:

- The brand, device type and model Claude is looking up.
- The command to send to your device: which signal, and how many times.
- The names given to saved remotes and their buttons.
- An access token from the sign-in, which is tied to one Estiax.

Your conversation with Claude, and any photos or files you share in it, are not
sent to the Estiax service. Anthropic handles your conversation under its own
privacy policy.

## What the service sends back to Claude

- The signals it found, and whether your Estiax sent the one Claude asked for.
- The saved remotes on your Estiax and their button names.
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
- A salted hash of the network it is on. The sign-in page uses this to offer
  the Estiax that is on the same network as you. The network address itself is
  not kept in the service's database.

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

The Estiax website has a button, "Open my remote control". When you press it
and then press the button on your Estiax, your Estiax tells the service its
address on your home network, and the service passes that address to the page,
which shows it as a link. To pair the two, the service looks at the internet
(IP) address each one comes from. It holds the home-network address in memory
for one minute at most and stores neither address: not in its database, and not
in a log of its own.

The service does not keep the commands it passes on, or what Claude looked up.
Saved remotes are stored on the Estiax itself, not on the service. So is your
WiFi password, which the Estiax never sends to the service.

## How long it is kept

| What | How long |
|---|---|
| The commands Claude sends, and what it looks up | Not kept by the service. They are passed on to your Estiax or to the signal databases. |
| Cloudflare's log of each request | Seven days. |
| Cloudflare's copy of a public signal file the service has read | Up to one day. The copy is kept by file, not by person. |
| The IP address of sign-in tries, with its count | 30 days after the last try counted from that address. A cleanup runs every hour. |
| The link between your Claude connection and your Estiax | 30 days from the sign-in. After that you sign in again. A factory reset removes it sooner. |
| Access tokens | One hour each. The app gets a new one by itself while the link lasts. |
| The registration of the app that signed in | 90 days, renewed while the app keeps using its link. For an app that publishes these details itself, the service keeps a copy of them for up to seven days instead. |
| A sign-in that is under way | 10 minutes. |
| The sign-in cookie in your browser | Until you finish or cancel the sign-in, and 10 minutes at most. |
| The address your Estiax gives when you use "Open my remote control" | Not stored. The service holds it in memory until the page you pressed the button on has it, for one minute at most. |
| The hash of a sign-in code | The code works for 10 minutes. Its hash is deleted when the code is used, when a new code is next given out, or on a factory reset. |
| The record of each Estiax: its id, the hash of its secret, its firmware version, when it first and last connected, and the hash of its network | Until you ask for it to be removed. It is not deleted automatically, and a factory reset does not delete it. The network hash is replaced each time the Estiax connects. |

## Who else handles the data

- **Cloudflare** hosts the service and its database, and keeps a log of each
  request the service receives for seven days. A log entry holds the time, the
  address requested on the service, the request's headers and the outcome. The
  headers include the IP address the request came from, and Cloudflare adds
  what it works out from that address, such as the country and city. A log
  entry does not hold the content of the request, so it does not hold the
  brand, model, command or names in a tool call. The access token is blanked
  out.

  Requests come from four places: the computer that sends Claude's tool calls,
  your browser when you sign in, your browser when you use "Open my remote
  control" on the Estiax website, and your Estiax. For your Estiax the log
  holds the IP address of your home network and the Estiax's id.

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
- Cloudflare's request log covers these requests in the same way, for seven
  days.

## What the data is used for

Only to run the service: to pass commands to the right Estiax, to let you sign
in, to show you the link to your Estiax's own page, and to keep other people
from linking to an Estiax that is not theirs.

## Your choices

- **Disconnect.** Disconnecting the Estiax connector in Claude stops Claude
  from reaching your Estiax. The service's record of the link is deleted 30
  days after the sign-in at the latest.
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
