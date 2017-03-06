### Game Data

Aside from raw Graphics and Sound data, the game will need more information. 

### Music

Music in the game needs more data than just audio files. This data will help facilitate when midi pads are triggered and where in a song to play from after a pause screen. Additionally, each music track will need a data file identifying the following:
* Song Name
* Song Artist
* BPM
* List of stems (audio files composing the track)
* Offset milliseconds
* Number of bars
* Note check precision
* Tail milliseconds
* Beginner Song Note Data
* Advanced Song Note Data
* Beginner high score
* Advanced high score

### Note Data

A song will be defined under a sequence of notes. Each note will have the following data:

* Midi Pad
* Associated Stem
* Bar Number
* Fraction time
* Offset milliseconds

*NOTE*: The note check precision in the song should be the GCD of the fraction time for all notes. This could be calculated at runtime, but it would be more efficient to take up 4-8 bytes of data in a datafile instead. 