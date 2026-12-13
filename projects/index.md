# My Projects

These are collection of ideas, experiments, creations exploring and a journey of bringing possibilities to life.

This section documents my journey from initial concepts to physical prototypes, including the research, design decisions, experiments and challenges along the way.

## Project 01 — Predefined-Message Wireless Communicator

*A compact wireless device for exchanging short, predefined messages between students.*

| Project snapshot | |
|---|---|
| **Focus** | Electronics, wireless communication, user interfaces, and product design |
| **Status** | Concept and early development |
| **Intended setting** | School, where device use and network access are permitted |
| **Core idea** | Two connected devices exchange selected messages over a Wi-Fi network |

### Overview

A small, portable electronic device designed to make communication between friends at school simple, quick, and interactive.

The idea is to create a pair of connected devices that exchange short messages over a Wi-Fi network, with the school network as the intended setting where permission and network access allow. Instead of typing their own messages, users choose from predefined conversational messages such as “Hello,” “See you,” “Good luck,” and “Bye.” A message selected on one device is sent to another connected device and shown on its small display.

### The Problem

Students can have trouble communicating efficiently at school without using unauthorized devices. The project explores whether a simple, dedicated device could offer a more appropriate way to exchange brief messages.

### The Concept

The project explores how a simple electronic device can create opportunities for everyday interaction without relying on lengthy text conversations.

By limiting communication to short, predefined messages, the device aims to make interactions straightforward while keeping the experience playful and accessible. The aim is to offer a simple, school-appropriate way to exchange brief messages without needing to carry a phone or use a messaging app during school hours.

### Key Features

- Wireless communication over a Wi-Fi network, where device-to-device communication is permitted.
- Ability to send predefined messages between connected devices.
- A selection of short conversational messages.
- A small display to show received messages.
- Simple physical controls for selecting and sending messages.
- A compact and portable design.

### Design Consideration

School Wi-Fi networks may prevent devices from communicating directly through client isolation. The project therefore treats network permission and device-to-device connectivity as requirements to test early.

### Materials Needed
Electronics

2 × Wi-Fi-enabled microcontroller boards, such as ESP32 or ESP32-S3

2 × small displays, such as 0.96-inch OLED or 1.8-inch LCD modules

2 × sets of push buttons

2 × rechargeable Li-Po batteries with charging and protection modules

Breadboards or prototyping boards

Jumper wires and connectors

USB cables and power adapters

Enclosure and fabrication

3D-printed enclosure parts or laser-cut acrylic sheets

PLA filament or acrylic sheet

Small screws, standoffs, and fasteners

Tools and testing

Computer with Arduino IDE or PlatformIO

Soldering iron and solder

Multimeter

Wire strippers and cutters

Design Consideration
School Wi-Fi networks may prevent devices from communicating directly through client isolation. The project therefore treats network permission and device-to-device connectivity as requirements to test early.

### My Goal

I want to explore how electronics, programming, and digital fabrication can come together to create a functional communication device.

Through this project, I hope to learn about wireless communication, microcontrollers, user interfaces, and physical product design. I also want to understand how technical decisions are affected by real-world constraints such as network security and school rules.

### My Inspiration

I got the inspiration for this project when I noticed that students can have trouble communicating efficiently at school without using unauthorized devices.

While thinking about a solution, I came across pagers, which use radio frequencies to receive short messages. Traditional pagers are mainly one-way, although two-way pagers also exist . I was inspired by the idea of a simple, dedicated device for short messages, but I decided to explore Wi-Fi as a different way to connect the devices.


# Project 02 — 3D-Printed Cassette MP3 Player
A portable digital music player designed around the familiar form of a cassette tape.

| Project snapshot | |
|---|---|
| **Focus** | Digital audio, electronics, 3D printing, and industrial design |
| **Status** | Concept and early electronics planning |
| **Display** | LCD showing song information and animated cassette reels |
| **Core idea** | An ESP32-S3-based music player inside a cassette-style enclosure |
| **Audio** | microSD playback, miniature speaker, and 3.5 mm headphone output |

### Overview

A portable digital music player inspired by the appearance of a traditional cassette tape. The project explores the combination of retro industrial design and modern digital audio technology.

The device is intended to play music files stored on a microSD card and feature a small LCD screen that displays the currently playing song. The interface will also incorporate animated cassette reels, creating a visual connection between the digital music experience and the original cassette format.

### Design Concept

The physical enclosure will be designed as a two-piece, 3D-printed cassette shell. It will incorporate a recessed front area for a custom graphic label, tactile buttons along the top edge, and a display integrated into the front design.

The aim is to preserve the recognizable appearance of a cassette while incorporating the functionality of a modern portable music player.

### Proposed Features

Digital music playback from a microSD card.

LCD display showing song information and playback status.

Animated cassette reels on the display.

Physical buttons for playback, navigation, and volume.

Built-in miniature speaker.

3.5 mm headphone output.

Rechargeable portable power source.

Custom-designed 3D-printed enclosure.

### Proposed Electronics

The initial design explores using an ESP32-S3 microcontroller as the main controller, alongside a microSD card reader, an LCD display, an external I2S audio codec or DAC, a speaker amplifier, a miniature speaker, a 3.5 mm headphone output, and a rechargeable battery with charging and protection circuitry.

The ESP32-S3 would handle file reading, user input, display graphics, and audio data. The external audio components would handle digital-to-analog conversion and amplification. Espressif’s ESP32-S3-Korvo-2 board demonstrates a similar architecture with a microSD slot, an ES8311 audio codec with a headphone driver, and an NS4150 speaker amplifier.

### Materials Needed

Electronics:

ESP32-S3 development board

microSD card reader module and microSD card

Small LCD display module

External I2S audio codec or DAC

Speaker amplifier module

Miniature speaker

3.5 mm headphone jack or breakout board

Tactile push buttons

Rechargeable Li-Po or Li-ion battery

Battery charging and protection module

Power switch

Jumper wires, connectors, and prototyping board

USB cable and power adapter

Enclosure and fabrication

3D-printed cassette shell parts

PLA or PETG filament

Small screws, standoffs, and heat-set inserts

Custom front label or printed graphic

Optional acrylic or transparent display window

Tools and testing

Computer with Arduino IDE or PlatformIO

Soldering iron and solder

Multimeter

Wire strippers and cutters

Calipers for measuring the enclosure and internal components

Access to a 3D printer

### Design Consideration

The audio path is the most important electronics detail to finalize. The speaker and headphones require a proper audio codec or DAC and an amplifier stage; the ESP32-S3-Korvo-2 uses an ES8311 codec with a headphone driver and an NS4150 speaker amplifier.

The enclosure also needs careful mechanical planning so that the display, buttons, speaker, battery, and circuit boards fit inside the cassette shell. A cardboard or low-cost 3D-printed mockup would help test the layout before printing the final enclosure.

### My Goal

I want to explore how digital fabrication, electronics, programming, and industrial design can be combined to transform a familiar object into something new.

I am particularly interested in creating an interface that does more than simply display information, but also contributes to the identity and experience of the device.


### Cassette MP3 Player — Initial Design

![Cassette MP3 Player Sketch](./Cassette_sketch.png)
