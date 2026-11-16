# Flexible clock models in DiFX2.0

In DiFX1.5, the clock model for each station was specified simple as an
offset (with a reference time implicitly defined as the start of the
model for that correlation) and a rate. In DiFX2.0, you can specify a
clock model of any order up to that used by the interferometer model
(typically 5th order) and you can (must) explicitly set the reference
time. [vex2difx](vex2difx) usually handles this automatically by
grabbing the clock information from the annotated vex file, but you can
override it in the .v2d file (see the [vex2difx](vex2difx) doco for
details of the syntax).
