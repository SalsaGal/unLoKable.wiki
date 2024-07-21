A custom format for exporting labels from SND and MUS files.

## Header

The magic number should be "LBLa".

| Name         | Type                    | Endianness |
| ------------ | ----------------------- | ---------- |
| Magic number | ASCII character x4      | N/A        |
| Label count  | Unsigned 32 bit integer | Little     |

## Labels

There are as many labels as specified in the header. Each offset specifies the beginning index of the label.

| Name   | Type                          | Endianness |
| ------ | ----------------------------- | ---------- |
| Labels | Unsigned 32 bit integer array | Little     |
