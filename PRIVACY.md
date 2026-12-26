# Estiax privacy policy

Effective 26 December 2026.

This policy covers the Estiax plugin for Claude and the Estiax service it
connects to, at `connect.estiax.com`. The service passes commands from Claude
to the Estiax device in your home.

## In short

- There are no accounts. The service has no name, email address or password
  for you.
- The service receives the commands Claude sends to your Estiax, and what
  Claude looks up to find them. It does not receive your conversation.
- It keeps a small record about each Estiax, so that the right Estiax answers
  the right person.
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
  not kept.

About signing in:

- The record that links your Claude connection to your Estiax, which the
  sign-in system needs so that your access keeps working.
- The code your Estiax shows for signing in, as a hash. A code lasts 10 minutes
  and works once.
- The internet (IP) address that sign-in tries come from, with a count of the
  tries that failed or were not confirmed. This slows down guessing.

The service does not keep the commands it passes on, or what Claude looked up.
Saved remotes are stored on the Estiax itself, not on the service. So is your
WiFi password, which the Estiax never sends to the service.

## Who else handles the data

- **Cloudflare** hosts the service and its database, and logs the requests the
  service receives.
- **jsDelivr.** To find remote-control signals, the service reads two public
  databases through the jsDelivr CDN. Those requests come from the service,
  not from you. They name only the signal files being read: a brand, a device
  type and sometimes a model.

The data is not shared with anyone else, and it is not sold.

## What the data is used for

Only to run the service: to pass commands to the right Estiax, to let you sign
in, and to keep other people from linking to an Estiax that is not theirs.

## Your choices

- **Disconnect.** Disconnecting the Estiax connector in Claude stops Claude
  from reaching your Estiax.
- **Factory reset.** Holding the button on your Estiax for 10 seconds removes
  its saved remotes and WiFi details, and makes the service drop every link
  between an assistant and that Estiax.
- **Ask for removal.** To have the service's record of your Estiax removed, or
  to ask what it holds, email hello@estiax.com. Give the name your Estiax
  shows, such as `Estiax-1A2B`, so the right record can be found.

## Children

Estiax is not directed at children, and the service does not knowingly collect
personal information from them.

## Changes

Changes to this policy are published in this file. The date at the top shows
when it last changed, and the file's history on GitHub shows what changed.

## Contact

Questions about this policy, and requests about your data: email
hello@estiax.com.

If you write to that address, Estiax receives your email address and whatever
you put in the message, and uses them to answer you.
