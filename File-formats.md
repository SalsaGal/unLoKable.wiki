## `snd`/`smp` Format

`.snd`/`.smp` is a proprietary format developed by Crystal Dynamics. Its purpose is to store sequences, custom samples, instrument attributes, etc... Very similar concept to Sony's format (.SEQ/.VH/.VB/.VAB) developed for the PlayStation, or in broader terms, it's a similar concept to MIDI files with their respective SoundFonts or DownLoadable Sounds (.mid/.sf2/.dls). The format is used in Crystal Dynamics games that were developed between 1994 to 2000.

### `snd` Header

There are three revisions, while no official name is given we have named them:

| Name          | Description                                                  |
| ------------- | ------------------------------------------------------------ |
| `soul-reaver` | The latest revision that can be found in later Crystal Dynamics games such as "Soul Reaver" and "Walt Disney's World Quest - Magical Racing Tour". |
| `prototype`   | A revision that can be found in early prototypes of the game "Soul Reaver", but it's possible it can be found in other places as well. |
| `gex`         | An old revision that can be found in early Crystal Dynamics games such as "Gex". |

### Soul Reaver Header

| Name                | Type                    | Endianness |
| ------------------- | ----------------------- | ---------- |
| Magic number        | ASCII character x4      | N/A        |
| Header size         | Unsigned 32 bit integer | Little     |
| Bank version        | Unsigned 32 bit integer | Little     |
| Number of programs  | Unsigned 32 bit integer | Little     |
| Number of zones     | Unsigned 32 bit integer | Little     |
| Number of waves     | Unsigned 32 bit integer | Little     |
| Number of sequences | Unsigned 32 bit integer | Little     |
| Number of labels    | Unsigned 32 bit integer | Little     |
| Reverb mode         | Unsigned 32 bit integer | Little     |
| Reverb depth        | Unsigned 32 bit integer | Little     |

### Prototype Header

| Name                | Type                    | Endianness |
| ------------------- | ----------------------- | ---------- |
| Magic number        | ASCII character x4      | N/A        |
| Header size         | Unsigned 32 bit integer | Little     |
| Bank version        | Unsigned 16 bit integer | Little     |
| Unknown             | Unsigned 8 bit integer  | N/A        |
| Number of programs  | Unsigned 8 bit integer  | N/A        |
| Number of zones     | Unsigned 16 bit integer | Little     |
| Number of waves     | Unsigned 16 bit integer | Little     |
| Number of sequences | Unsigned 16 bit integer | Little     |
| Number of labels    | Unsigned 16 bit integer | Little     |
| Reverb mode         | Unsigned 16 bit integer | Little     |
| Reverb depth        | Unsigned 16 bit integer | Little     |

### Gex Header

| Name                | Type                    | Endianness |
| ------------------- | ----------------------- | ---------- |
| Magic number        | ASCII character x4      | N/A        |
| Header size         | Unsigned 16 bit integer | Little     |
| Unknown             | Unsigned 8 bit integer  | N/A        |
| Number of programs  | Unsigned 8 bit integer  | N/A        |
| Number of zones     | Unsigned 16 bit integer | Little     |
| Number of waves     | Unsigned 16 bit integer | Little     |
| Number of sequences | Unsigned 16 bit integer | Little     |
| Number of labels    | Unsigned 16 bit integer | Little     |
| Reverb mode         | Unsigned 16 bit integer | Little     |
| Reverb depth        | Unsigned 16 bit integer | Little     |

## MUS/SAM format

## MSQ format

## CDS format

## MUL format

## ADS format

## VAG format

## VAB format