# Lingua Terra

A pixel-art adventure where you learn Spanish by living in a village and
talking with the people in it.

**Early development build.** Expect rough edges.

## Download

Get the latest build from [Releases](../../releases/latest): one zip each for
Windows, macOS and Linux. Unzip and run; `PLAYER_README.txt` inside the zip
covers first-run warnings on each system.

## Conversations need your own API keys

The world and its people run on your computer with no network. Talking with
characters uses Claude (what they say) and ElevenLabs (voices and speech),
paid for with your own accounts. Set `ANTHROPIC_API_KEY` and
`ELEVENLABS_API_KEY` in your environment before starting the game. The keys
are read from your environment only and sent only to those two services.

## About this repository

This repository holds releases only. The game's source is not public.

The tileset art is the Fan-tasy Tileset by Ventilatore, used under licence;
it is part of the game only and may not be extracted or reused. Other
credits are in `THIRD_PARTY_NOTICES.md` inside each download.
