# Arecibo Message Transmission Decoder

A lightweight tool that decodes the famous 1974 interstellar radio transmission from raw binary (`1,679 bits`) into visual ASCII art, audio file (.wav), and image format. 

## Features
* **ASCII Art Generation:** Renders the 73×23 bitmap grid directly in your terminal.
* **Audio Synthesis:** Converts the binary stream into a playable `.wav` audio file (simulating frequency-shift keying).
* **PNG Output:** Converts the binary stream into a visual image. 

## How It Works
Sent in 1974 from the Arecibo Observatory toward globular cluster M13, the message consists of **1,679 binary digits**. Because 1,679 is a semiprime number, it can only be arranged into a rectangle of **73 rows by 23 columns** (or 23×73, which produces gibberish), allowing any receiver to deduce the intended 2D image.
