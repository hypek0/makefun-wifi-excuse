# The Funniest One-Line Excuse Your Wi-Fi Gave for Dropping

[![Competition](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef?utm_source=github&utm_medium=readme&utm_campaign=bounty)
[![Rank](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef/hypek0/makefun-wifi-excuse/rank.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef?utm_source=github&utm_medium=readme&utm_campaign=bounty)
[![Reward](https://make.fun/badge/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef/hypek0/makefun-wifi-excuse/reward.svg)](https://make.fun/bounty/u-ishowspeed-the-funniest-one-line-excuse-your-wi-fi-b3f110ef?utm_source=github&utm_medium=readme&utm_campaign=bounty)

An entry for the make.fun bounty of the same name. `main.py` writes one line to `entry.txt` in the output directory — the excuse your Wi-Fi gives, in its own voice, for dropping you mid-whatever-you-were-doing:

> I dropped you because the printer woke up, joined the network, and started asking every device here for a firmware update.

## Why the printer

Most excuses in this field blame the router itself: it lost its dignity at 2.4GHz, it blinked orange, the microwave interfered, it faked its own death and rebooted, or the network went on strike. Those jokes are taken, so this one points at the real household menace. Everyone who has owned a Wi-Fi printer knows the pattern — it sleeps for weeks, ignores every job you actually send it, then wakes up at the worst possible moment and starts broadcasting to the whole house. The router is not the villain here; it is the exhausted bystander who finally gave up and let go of your connection while the printer made its rounds.

The punchline lands at the end: the printer is not printing, not scanning, not even asking for ink — it is going door to door asking every device on the network for a firmware update, like a neighbour collecting signatures. One sentence, one culprit, no explanation needed.

## Run it

```sh
MAKEFUN_OUTPUT_DIR=/output python3 main.py
cat /output/entry.txt
```

Python 3.13, standard library only, no network. The output directory comes from `MAKEFUN_OUTPUT_DIR` (falling back to `/output`); the program creates it if needed and writes the line to `entry.txt` inside it, followed by a newline. Nothing is read from stdin and nothing is printed to stdout.
