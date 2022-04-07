* A module has 4 quabos Q0..Q3.
* A quabo has 4 detectors D0..D3.
* A detector has 64 pixels, in an 8x8 array.

Thus a quabo has 256 pixels and a module has 1024 pixels.
A pixel has "coordinates" at each level of this hierarchy.

## Detector coordinates

Each detector is connected to a MAROC chip, which digitizes its output.
A MAROC chip has 64 "channels", 0..63.
When setting the parameters of a MAROC chip, GAINxx is the gain of channel xx.

The "Detector coordinates" of a pixel is (c, d)
where d is the number of the detector (0..3)
and c is the MAROC channel for that pixel (0..63).

## Quabo coordinates

The detectors in a quabo form a 2x2 array

    D0 D1
    D2 D3

The "quabo coordinates" of a pixel is (i, j),
where i and j are the row and column of the pixel in this array.

The function

    det_to_quabo(d, c, is_qfp)

takes the detector coordinates of a pixel and returns its quabo coordinates.
This mapping depends on whether the quabo is the old ("qfp") version.

## Module coordinates

The quabos in a module form a 2x2 array

    Q0 Q1
    Q2 Q3

Because of the way quabos are mounted in a module,
quabos Q1, Q2 and Q3 are rotated clockwise by
90, 180, and 270 degrees respectively.

The "module coordinates" of a pixel is (i, j),
where i and j are the row and column in this array.

The function

    quabo_to_module(i, j, quabo_num)

takes the quabo coordinates of a pixel,
and the number of its quabo (0..3)
and returns the pixel's module coordinates.