# Mondrian v1.0 by N4IP and Claude: hear it

<img src="icon.png" width="120" align="right" alt="Mondrian icon">

**M**ulticarrier **O**FDM **N**eural **D**igital **R**adio with an **I**ntegrated
**A**utoencoder **N**etwork. Only one of us has a ham license.

Mondrian is neural digital voice for HF radio. Speech goes through an ordinary SSB
transmitter as a 2.4 kHz wide signal, and comes back as clear speech at signal
levels where SSB is mostly noise.
It is made to sound like the person talking, without the robotic, buzzy
sound common in digital vocoders.

It is a neural autoencoder: one network turns speech into numbers that go straight
onto 47 carriers, and a second network turns what is received back into speech.
There is no bitstream.

This page is for listening: samples, a video and a Mac app. The code and the trained weights
are open source (MIT): **[mondrian-vocoder](https://github.com/ibelinp/mondrian-vocoder)**.

## Listen

[![Spectrograms of the original, ordinary SSB and Mondrian](demo.png)](https://ibelinp.github.io/mondrian-vocoder-demo/)

**[Open the listening page](https://ibelinp.github.io/mondrian-vocoder-demo/)** to play the video and all the samples.

The video is 30 seconds: the original, then ordinary SSB with a speech processor, then Mondrian. Same transmitter peak power, same noise: 0 dB SNR, where the noise in a 3 kHz channel is as strong as the signal.

The samples are a low-voiced man and a Japanese woman, with noise at 0 dB SNR and with
fading at 5 dB (two paths 2 ms apart, 1 Hz), each as the original, over ordinary SSB,
over FreeDV RADE V1 and V2, and over Mondrian. The files are in [audio](audio).

Mondrian never heard either voice in training. The radio link is simulated, with the
same noise and fading for all. RADE is sent at the same average power as Mondrian.

## What it gains

For the same speech score, against ordinary SSB at the same peak power:

| Score (PESQ) | Mondrian needs | SSB needs | Difference |
|---|---|---|---|
| 2.0, steady noise | -4 dB SNR | 18 dB SNR | **22 dB** |
| 2.0, moderate fading | 0 dB SNR | 29 dB SNR | **29 dB** |
| 2.0, fast fading | 1 dB SNR | 29 dB SNR | **28 dB** |

Simulated, 10 speakers, the same peak power for both, SNR in 3 kHz. SSB was tried with and without a speech processor and the better one counted. Scored with narrowband PESQ, so that SSB is not marked down for its 3 kHz audio. A score is not the same as being understood: PESQ is hard on noise, and a practised operator copies SSB well below these levels. So this says how much cleaner it sounds, not how much further you get through. On very strong, steady signals (40 dB) plain SSB scores the same. With fading, Mondrian itself breaks up below about -2 dB.

## What else it does well

| | |
|---|---|
| **Fades gracefully** | as the signal weakens the voice gets rougher little by little, instead of cutting out all at once |
| **Full voice** | 16 kHz audio, with sound up to 8 kHz; SSB stops near 3 kHz |
| **Made for HF** | trained through simulated fading and multipath; a notch in the band is treated as missing, not as wrong |
| **Any SSB radio** | plain audio in and out, 350 to 2650 Hz, in a normal SSB filter |
| **Easy on the transmitter** | peaks only 3 dB above the average power |
| **Tunes itself** | no exact tuning needed within about 200 Hz; locks in about 0.2 s |
| **Quiet** | no hiss between words or between overs |
| **Says who is talking** | callsign and grid locator are sent along with the voice |
| **Short delay** | 330 ms from mouth to ear, plus the radio and sound card |
| **Light** | about 8% of one core of a recent Mac for sending and receiving together; a 15 MB model |

The figures are from simulation.

## Try it on a Mac

**[Download Mondrian for Mac](../../releases/latest)** (36 MB, macOS 13 or later)

Made for Apple silicon. An Intel version, without RADE, is inside, but has not been tested.

[![The Mondrian app](app.png)](../../releases/latest)

Open the disk image, drag Mondrian to Applications and start it. Your voice, a
recording of your own or one of the voices inside goes through a simulated HF
link, live:

- Turn the SNR down and switch between **Mondrian** and **SSB (peak)**, which is SSB at the same peak power.
- Switch to **RADE V1** or **RADE V2** to hear FreeDV's neural modes with the same speech, noise and fading (Apple silicon only).
- Add fading, mistune the radio, or use a narrow filter.
- Use headphones with the microphone, or the sound goes round in circles.

The app transmits nothing and sends nothing over the network.

## Current version

**Mondrian v1.0** (signal Mondrian 1, weights 1.0, 19 December 2026), in the app and in the library. Stations using
Mondrian 1 can talk to each other, whatever the version of their app. The number changes only
when old and new no longer understand each other: [weights and compatibility](https://github.com/ibelinp/mondrian-vocoder#weights-and-compatibility).

## Coming next: Skylark

Skylark is a Mac and Windows app in the works that connects your computer to an Icom radio and puts Mondrian on the air. It also speaks FreeDV RADE V1 and V2, and works out by itself which one it is hearing. With Mondrian, the other station's callsign and distance appear along with the voice.

[![Skylark, hearing a simulated Mondrian station](skylark.png)](https://ibelinp.github.io/mondrian-vocoder-demo/#skylark)

**[Watch the video](https://ibelinp.github.io/mondrian-vocoder-demo/#skylark)**

The video is 37 seconds of the app on its built-in practice radio: the stations and the band are simulated. While it is sending, you hear the voice going into the microphone. Skylark has not been used with a real radio yet, and there is no download yet.

## How it compares

![Speech quality against signal strength](quality.png)

Narrowband PESQ, mean of 10 speakers, simulated. SSB has the same peak power as Mondrian, RADE the same average power. Scores below about 1.6 all mean mostly noise or broken speech.

### FreeDV RADE

In simulation Mondrian scores ahead of FreeDV RADE V1 and V2 from about 0 dB SNR up,
with and without fading. With noise at 2 to 5 dB SNR it reaches RADE's score with
**2 to 5 dB less signal**. The lead is largest in the fast fading test, because of its long path delay (4 ms). On the weakest signals
in moderate fading, below about -2 dB, RADE V2 scores better.

| PESQ, higher is better | Mondrian | RADE V1 | RADE V2 |
|---|---|---|---|
| No noise | **2.30** | 1.85 | 1.98 |
| Noise, 5 dB SNR | **2.04** | 1.75 | 1.83 |
| Noise, 0 dB SNR | **1.77** | 1.53 | 1.60 |
| Moderate fading, 5 dB SNR | **1.81** | 1.56 | 1.63 |
| Fast fading, 10 dB SNR | **1.85** | 1.43 | 1.08 |
| Moderate fading, -4 dB SNR | 1.15 | 1.10 | **1.24** |

Wideband PESQ, 10 speakers, the same simulated channel and average power for all three, SNR in 3 kHz. Moderate fading is 1 Hz with paths 2 ms apart, fast fading 2 Hz and 4 ms. RADE V2 was released in December 2026; these tests used its code of December 1. Mondrian uses a wider signal: 2.3 kHz, against about 2 kHz for RADE V1 and 0.82 kHz for V2. There has been no formal listening test.

## Escher, for VHF and UHF

[**Escher**](https://ibelinp.github.io/escher-vocoder-demo/) is Mondrian's sister for VHF and UHF, and is based on it. Both turn speech into numbers that go straight on the air. Mondrian spreads them over 47 carriers in an SSB channel; Escher puts them in the phase of one carrier of constant strength, which is what FM transmitters need.
It has its own [listening page](https://ibelinp.github.io/escher-vocoder-demo/) and Mac app, and the code is in
[escher-vocoder](https://github.com/ibelinp/escher-vocoder).

## Credits

Mondrian builds on the idea of FreeDV RADE by David Rowe and Jean-Marc Valin.

RADE in the app and the samples is the C version,
[rade_c](https://github.com/freedv/rade_c) (BSD license, David Rowe, Peter B Marks and
others), with parts of [Opus](https://opus-codec.org) (BSD license). Their license texts
are inside the app. The RADE authors had no part in this page or the app.

The voices are CC BY 4.0, converted to 16 kHz, trimmed, brought to the same
loudness, and passed through the links above:

| Voice | From |
|---|---|
| Irish woman (in the app and the Skylark video) | CSTR VCTK Corpus 0.92, speaker p266, sentences 002 to 004 |
| Low-voiced man | LibriSpeech train-clean-360, speaker 7832, 7832-114468-0000 |
| Polish man (in the app) | FLEURS, pl_pl, 5966558562634914374 |
| Japanese woman | FLEURS, ja_jp, 18091133708988275999 |

The model was trained on LibriSpeech, the CSTR VCTK Corpus 0.92 and FLEURS, all CC BY 4.0.
