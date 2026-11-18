# Rainbow
## A BASIC software creation system for retro computers

### About
I started working on this a few years back, but could never quite get it right. It started as a BASIC compiler for the Spectrum, then I added more tools and started to add other systems.

Because of this the Spectrum is the lead system and works best almost across the board. The Amstrad isn't terrible, but I never really got the hang of doing performant drawing or the colour system and the C64 was right out of my wheel house, so that has other issues.

But i'm releasing it anyway, it's barely functional. I attempted to make an asset system that could support multiple formats, including a base tracker style music tool that could generate music that covered Beeper, AY and SID (you can imagine how well that works).

I bit off more than I can chew to be honest. So i've updated it to use a more recent version of Flutter and uploaded it here.

There are docs in the /docs folder - generated using an LLM i'm afraid, it had been too long for me to remember everything about the project. I have tried to verify everything though - so it should be correct, it just might be missing some stuff.

### Prerequisites

* [Flutter](https://docs.flutter.dev/install) for the main IDE and compiler. (only needed if you download the source package)
* [Pasmo](https://pasmo.speccy.org/) for the Speccy, MSX and Amstrad
* [CC65](https://cc65.github.io/) for the C64.

### Settings

Set location of compilers and emulators. Special keys can be sent into emulators for auto-launching

<img width="912" height="744" alt="Screenshot 2026-11-18 at 23 57 15" src="https://github.com/user-attachments/assets/537c8a00-841c-4ce4-b871-7ade72d812cb" />
