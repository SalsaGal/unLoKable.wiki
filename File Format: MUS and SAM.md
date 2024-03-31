`.mus`/`.sam` files are a proprietary format developed by Crystal Dynamics. It stores sequences, custom attributes, etc.. It is similar in concept to Sony's `seq`, `vh`, `vb`, and `vab` files developed for the PlayStation, and MIDI files with their respective SoundFonts or DownLoadable Sounds (`.mid`/`.sf2`/`.dls`). It was used in Crystal Dynamics game that were developed from 2000 to 2007.

## Mus

### Header

There are currently two known versions of the `mus` header, 1.14 used in early 2000s Crystal Dynamics  games while 1.20 is used in later games.

The magic number should be "Mus!".

#### 1.14

| Name                      | Type                    | Endianness |
| ------------------------- | ----------------------- | ---------- |
| Magic number              | ASCII character x4      | N/A        |
| Header size               | Unsigned 32 bit integer | Little     |
| Bank version              | Unsigned 32 bit integer | Little     |
| Reverb volume             | Signed 32 bit integer   | Little     |
| Reverb type               | Signed 32 bit integer   | Little     |
| Reverb multiply           | Signed 32 bit integer   | Little     |
| Number of sequences       | Unsigned 32 bit integer | Little     |
| Number of labels          | Unsigned 32 bit integer | Little     |
| Label offsets table start | Unsigned 32 bit integer | Little     |
| Number of waves           | Unsigned 32 bit integer | Little     |
| Number of programs        | Unsigned 32 bit integer | Little     |
| Number of presets         | Unsigned 32 bit integer | Little     |

#### 1.20

| Name                      | Type                    | Endianness |
| ------------------------- | ----------------------- | ---------- |
| Magic number              | ASCII character x4      | N/A        |
| Header size               | Unsigned 32 bit integer | Little     |
| Bank version              | Unsigned 32 bit integer | Little     |
| Reverb volume             | Signed 32 bit integer   | Little     |
| Reverb type               | Signed 32 bit integer   | Little     |
| Reverb multiply           | Signed 32 bit integer   | Little     |
| Number of sequences       | Unsigned 32 bit integer | Little     |
| Number of streams         | Unsigned 32 bit integer | Little     |
| Stream BPM                | Unsigned 32 bit integer | Little     |
| Stream Info Offset        | Unsigned 32 bit integer | Little     |
| Number of labels          | Unsigned 32 bit integer | Little     |
| Label offsets table start | Unsigned 32 bit integer | Little     |
| Number of waves           | Unsigned 32 bit integer | Little     |
| Number of programs        | Unsigned 32 bit integer | Little     |
| Number of presets         | Unsigned 32 bit integer | Little     |