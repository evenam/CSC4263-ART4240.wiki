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

*NOTE*: The note check precision in the song should be the GCD of the fraction time for all notes. This could be calculated at runtime, but it would be more efficient to take up 4 bytes of data in a datafile instead. 

### Playing the Song

To play a song, the midi files will be played. A bar timer will be started at the song BPM after offset milliseconds have elapsed. Once the bar count is started, the song will begin checking each note at the note check precision interval. If it determines from note data that the bar number and fraction time line up with the current bar and time elapsed in the song, it waits for the offset milliseconds in note data to trigger the note. Once the bar timer hits the number of bars in the song, the track will continue to play until trail milliseconds have elapsed.  