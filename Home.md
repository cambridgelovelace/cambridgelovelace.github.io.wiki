We started exploring how to program the Analytical Engine using the [simulator](http://www.fourmilab.ch/babbage/cmdline.html)

Example programs:

To divide 7 by 5 and print the remainder:

    T1
    N275 7
    N302 5
    /
    L275
    L302
    P'

To find the absolute value of a number:

    T1
    N001 0
    N002 -77
    -
    L001
    L002
    CF?1
    S002
    . print register 2
    L002
    P

(Replace the -77 with any number as the input)