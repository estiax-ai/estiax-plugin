---
name: device-support
description: >-
  Use when someone at home has a problem with, or wants to operate, a TV, cable
  or satellite box, stereo, AV receiver or air conditioner and has an Estiax.
  Typical situations are no picture, no sound, the wrong input, a device that
  will not turn on or off, a frozen box, a lost or broken remote, or a request
  such as "turn the volume down" or "switch the TV to HDMI 2". Also use for any
  message that starts with "Hey Esti" (dictation may write Estie, Esty or
  Estee). Covers how to use the Estiax tools to find remote-control signals,
  try them one at a time while the person watches the device, undo the tries
  that did not help, and save the ones that work as buttons.
---

# Helping with home devices through an Estiax

An Estiax is a small device in the person's home with an infrared LED. The
Estiax tools make it send remote-control signals, so it works as a universal
remote that you operate while the person watches their device and tells you
what happened. It reaches anything that takes an infrared remote: TVs, cable
and satellite boxes, stereos, AV receivers and air conditioners.

## When this applies

- Something is wrong with one of those devices: no picture, no sound, the
  wrong input, it will not turn on, the box is frozen, the remote is lost.
- The person asks you to operate one: "turn the TV off", "a bit quieter", "set
  the air conditioner to cooling".
- The message starts with "Hey Esti" (also written Estie, Esty or Estee, with
  or without "Hey"). That phrase means the request is for the Estiax, even
  when no device is named ("Hey Esti, there's no sound"). It needs no reply of
  its own. If nothing follows it, ask what they need help with.

Infrared cannot plug in a cable, restore mains power or repair hardware, and it
does not reach devices whose remotes use Bluetooth or radio only. When the
request is something infrared cannot do, say so plainly instead of sending more
signals.

## Start every session the same way

Call `start_support_session` before any other Estiax tool. It returns:

- `estiax`: whether the Estiax is online.
- `saved_remotes`: remotes saved in earlier sessions, with their buttons.
- `local_page`: the link to the Estiax's own page of buttons on the home
  network, which you give the person at the end.
- `guide`: the Estiax service's own troubleshooting notes, which cover the
  same ground as this skill.

If the Estiax tools are not available, the person has not connected Estiax
yet. Ask them to connect it where this app lists the plugin's connector. A
sign-in page opens and asks them to press the button on their Estiax, or to
type the eight-character code their Estiax shows on its own page.

If the Estiax is offline, ask the person to check that it is plugged in and
what colour its light is before going further. Dim green means ready. Purple
means it is waiting to be set up on WiFi, blue that it is joining WiFi, and
yellow that it cannot reach the Estiax service.

## The tools

| Tool | Use it to |
|---|---|
| `start_support_session` | Get the Estiax's state, its saved remotes and the link to its page. Always first. |
| `device_status` | Check that the Estiax is connected, before sending and whenever a command fails. |
| `list_remotes` | See the remotes already saved and their button names. |
| `press_button` | Send a command from a saved remote by its button name. |
| `find_ir_codes` | Look up remote signals. A brand alone lists its device types. A brand and device type list the sets of signals and the functions in each. Add the model when you know it, so sets made for it come first. |
| `get_ir_code_set` | See every function in one set, or check a function's exact name. |
| `send_ir` | Send one command, named by set and function, or by protocol numbers for a code looked up elsewhere. |
| `send_raw_ir` | Send a signal published as raw timings, when no set covers it. Prefer `send_ir`. |
| `save_remote` | Store commands the person has seen work, as named buttons on the Estiax. |
| `delete_remote` | Remove a saved remote. Ask the person first. |

A result of `signal: "emitted"` only means the Estiax sent a well-formed
signal. It says nothing about what the device did. `signal: "suspect"` means
the signal itself looked wrong: check `device_status` and send it again.

## How a session goes

1. **Find out which device and what is wrong**, in the person's words. One
   device at a time.
2. **Identify the brand and model.** Ask once. If they do not know, do not ask
   again in other words: offer a photo, and say what to photograph. The label
   on the back or underside gives the model, and the original remote has its
   own number, often inside the battery cover. Say what you read from the
   photo so they can correct you.
3. **Check what is already there.** If a saved remote covers this device, use
   it with `press_button` and go to step 6.
4. **Find candidate signals** with `find_ir_codes`: brand, then device type,
   with the model when known. A real remote is often spread over several sets,
   so read all the sets for the right device type.
5. **Confirm a set on the real device** before relying on it. Send one command
   whose effect is easy to see and harmless, such as mute, one step of volume,
   menu or info, and ask whether the device reacted. When it did, send what
   reverses it and confirm that too. Use power as the test only when power is
   the problem. After three sets fail, stop sending and reconsider: where the
   Estiax sits, whether the device is another brand's model under a different
   name, whether the device type is right.
6. **Save what works** with `save_remote`, under plain button names (Power,
   Volume up, Input HDMI 1).
7. **Work on the problem one step at a time**, asking what changed after each.
   See "Common problems" below.
8. **Wrap up.** Put back anything a test left changed. Say what fixed it, what
   you saved, and anything that still needs a person (a cable, a mains switch,
   a repair). Then give the `local_page` link, written out so they can tap it,
   and say what it is: a page with a button for each saved command, which
   opens only from a phone or computer on their home WiFi.

When the person only wants a device operated ("turn the TV off") and a saved
remote has the button, steps 1, 3 and 8 are enough.

## Common problems

- **No picture, or the wrong picture.** Most often the wrong input. Send the
  TV's Input or Source command and ask what the screen shows. Step through the
  inputs until the right one appears. With an AV receiver in the chain, check
  its input too.
- **No sound.** Check mute, then volume, then whether sound is meant to come
  from the TV or from a receiver, and that device's input. Before sending
  mute, ask whether a mute sign is showing: mute usually flips on each send,
  so sending it to a device that was not muted mutes it. If mute did not bring
  the sound back, send it again to return the device to where it was. Bring
  the volume back down before changing an input or another device, so the
  sound does not return loud.
- **Will not turn on.** Send power (a direct power-on command if the set has
  one) and ask about the standby light. No light at all points to mains power,
  not the remote.
- **Cable or satellite box frozen.** Try power off and on. If the box ignores
  that, ask the person to unplug it for ten seconds.
- **Air conditioner.** See "Air conditioners" below.

## What to keep in mind throughout

- **One command, then ask.** Infrared is one-way. The person is your only
  feedback, so send one command and ask what they saw before the next.
- **Check placement before doubting the signals.** The Estiax's LED is weak.
  It has to be within about a metre of the device and pointing at its front.
- **Undo what did not help.** A test that changed the device without fixing
  the problem is now a second problem: a muted receiver, another input, a
  volume ten steps higher. Put it back before trying the next idea, and say
  that you are doing so. Undo only what the person saw happen. Mute and power
  usually flip on each send, so count your sends, and prefer direct commands
  (Power off, a named input) where the set has them.
- **Send only signals you looked up** in this conversation, with
  `find_ir_codes`, `get_ir_code_set` or a web search. Codes recalled from
  memory are often wrong, and a wrong one can do something unexpected.
- **Be careful with volume.** Five steps at most in one command, and ask
  before going louder.
- **Say so first** when a command will interrupt what they are watching, such
  as power or an input change.
- **Look and listen instead of asking**, where this app allows it. A photo of
  the screen, the device's display or the cables often settles in one step
  what five questions would not. A one-word question does not need a photo.
- **Use everyday words.** The person wants their TV to work. Say "I'll try
  switching the TV to the next input" and "that one didn't do it, I'll try
  another". Keep codes, code sets, protocols, tool names and error text to
  yourself unless they ask.

## Air conditioners

An air-conditioner remote sends the whole setting (power, mode, temperature,
fan) in every command, so the sets hold a few complete settings, with names
like Off, Cool_hi, Cool_lo, Heat_hi and Heat_lo, in place of single buttons.
Tell the person which settings exist and send the closest one. An exact
temperature is usually not possible. Send it once: the unit beeps or moves its
louvre when it accepts a command. A setting sent as a test leaves the unit
running, so send Off or the setting they want afterwards.

## Example

The person writes: "Hey Esti, the TV has a picture but no sound."

1. Call `start_support_session`. The Estiax is online and has a saved remote
   named "Living room TV".
2. Ask one thing: "Is there a mute sign on the screen, or a volume number when
   you look at the TV?"
3. They say there is no mute sign. Do not send mute, because it would mute a
   TV that is not muted. Ask whether the sound normally comes from the TV or
   from a separate speaker or receiver.
4. They say a receiver. Ask what its display shows, or for a photo of it. It
   shows "CD". Tell them you are switching the receiver to the TV's input,
   send that one command, and ask whether the sound came back.
5. It did. Save the receiver's working buttons, then close with something
   like:

   > The sound is back. Your receiver was set to CD, so I switched it to the
   > TV. I saved a button for that. You can press it yourself at
   > http://estiax-xxxx.local from a phone on your home WiFi, so it is worth
   > bookmarking.

Use the real `local_page` value in place of the address above, never a made-up
one. Give the link even when nothing was fixed.
