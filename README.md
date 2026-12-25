**English** · [Español](README.es.md)

<h1 align="center">OurCeremony</h1>

<p align="center">
  <strong>Every name on screen, every moment on time.</strong><br>
  Run a graduation or a school ceremony from one window: the programme, the music, the cameras and the names.
</p>

<p align="center">
  <img alt="Status: beta" src="https://img.shields.io/badge/status-beta-orange">
  <img alt="Windows and macOS" src="https://img.shields.io/badge/Windows%20%C2%B7%20macOS-1d56c9">
  <a href="LICENSE"><img alt="License: GPL-3.0" src="https://img.shields.io/badge/license-GPL--3.0-2ea44f"></a>
</p>

<p align="center">
  <img alt="The start screen: templates, saved work and the assistant" src="docs/screenshots/en/start.jpg" width="860">
</p>

At a school ceremony, the same person usually plays the anthem, looks for the next name and films with a phone.
OurCeremony puts the whole programme in order. You press "Next moment", and the ceremony moves on.

## What you can do

- **Follow the programme step by step.** Opening, anthem, speeches, awards, closing. Each moment shows how long
  it should take, and one button leads to the next.
- **Call every graduate without mistakes.** Paste the list from the office and the program marks what is worth
  checking, such as a missing accent. Note how each difficult surname is said. If the list changes that morning,
  paste it again and nothing is lost.
- **Handle what happens on the day.** If someone is absent, skip them. If they arrive late, they go back in line.
  If a name came out wrong, correct it and it changes on screen.
- **Have the announcer read what everyone sees.** The teleprompter shows whose turn it is, who is next and how to
  say it.
- **Protect anyone without image permission.** They are still called, with a wide shot, and the
  program warns you if something else is showing.
- **Have the anthem and the music ready.** Put the pieces in order before you start, so nobody has to look for
  a file in front of the audience.
- **Choose what each screen in the hall shows.** The stage, the names or the title of the ceremony.
- **Look after the families who could not come.** Schedule the YouTube live event days before. The ceremony's page
  tells them how many names are left until theirs, and can alert them with a sound.
- **Build up a mural of names.** Each graduate joins those who have already gone up, in the hall, on the stream and on
  the page.
- **Give each family their moment.** At the end, the program makes one folder per graduate, with their video and
  photos taken from the recording. You can also send them the exact minute.
- **Ask for what you need in plain words.** "Set up the graduation with the list of graduates", "Write the
  closing words". The built-in assistant sets it up.

<p align="center">
  <img alt="At work: what the audience sees, the scenes below and the tools for the job on the sides" src="docs/screenshots/en/work.jpg" width="860">
</p>

<p align="center">
  <img alt="The page the audience opens on their phone or computer" src="docs/screenshots/en/page.jpg" width="600">
</p>

## Start from a ceremony, not from a blank screen

| Template | When to use it |
|---|---|
| **National day or anniversary** | Anthem, flag and speeches |
| **Graduation** | Each graduate, with their name on screen |

Six steps take you from the list of names to the recording: prepare, names, anthem and music, screens, the
ceremony, finish.

Four themes change the whole look with one click: Courtyard, Autumn, Spring and Gala.

<p align="center">
  <img alt="The same start screen in another theme" src="docs/screenshots/en/themes.jpg" width="860">
</p>

## Try it

> [!NOTE]
> There is no installer to download yet. The first one will appear under **Releases** in this repository.
> Until then, you can build it from source.

You need Windows 10 (1809) or later, 64-bit, or a Mac with Apple Silicon and macOS 13.3 or later.
With both repositories side by side:

```bash
git clone https://github.com/broadcast-appliance/ourceremony.git
git clone https://github.com/blairq/broadcast-appliance.git
cd broadcast-appliance
git checkout "$(cat ../ourceremony/BASE)"
make deps
make app VERSION_ARCHIVO=../ourceremony/version.json BUILD_DIR=build/ourceremony
```

These commands are for a Mac. The
[build guide](https://github.com/blairq/broadcast-appliance/blob/master/docs/en/building.md) lists the tools you
need first and the steps for Windows.

## Good to know

- **The interface comes in English and Spanish.** You can write to the assistant in your own language.
- **The assistant uses an account of yours:** Claude or Google Antigravity, or, under "Advanced", OpenCode or
  an API key. Everything else works without it.
- **This is a beta.** Rehearse with your own equipment and connection before anything important.

## How it is made

OurCeremony is an edition of [Broadcast Appliance](https://github.com/blairq/broadcast-appliance), a free live
production studio. It runs on the same engine and shows only what this job needs. This repository holds the
settings of the edition; the program's code, and the place to report problems or contribute, is the main
repository. The files here are generated from it, so changes belong there.

## License

Free software under the [GPL-3.0](LICENSE).
