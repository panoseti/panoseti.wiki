PanoSETI uses its own format (PanoSETI File Format, or PFF) for data files.
PFF is designed for simplicity and speed.



## Format
A PFF file is a sequence of blocks,
each of which is either text (e.g. a JSON doc) or a binary image.
Each block starts with a "block type" byte (see values below).
Text blocks are terminated with a zero byte.

## API (C++)