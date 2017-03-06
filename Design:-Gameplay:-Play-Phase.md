## The Play Phase

The _Play Phase_ is the main point of focus for the game. During this phase, the user is presented with input cues int time with the song, and he is expected to tap the midi pad in rhythm with the cues to score points.

### The Midi Pad

At the bottom of the screen in this phase is the **Midi Pad**, it is a matrix of nine buttons that the player needs to press to play along with the song. A button will flash to let the player know that he needs to press the button soon, and when he presses the button, the button will light up and have a visual effect applied to it to give feedback to the player.

### The UI Elements

Above the midi pad is reserved for communicating game state to the player, as well as visual effects. At the very top of the screen will be the score indicator. The player will receive points for playing on the midi pad in rhythm, with more points being awarded for being closer to the beat of the song. A multiplier will also be shown and will multiply the points given per note hit; the multiplier increases with many notes hit correctly in a row. 

### The Dancer

Below the score indicator is the **Dancer**, an animation of a dancing character who dances along with the music. The dancer's moves are randomly chosen throughout the song, but they are in rhythm with the music. At the moment, the dancer has no interactable element.

### The Audio Visualizer

Just below the dancer is the **Audio Visualizer**, a live visual rendering of the audio. A _spectrogram_ is generated from the audio in real time using a [FFT](https://en.wikipedia.org/wiki/Fast_Fourier_transform) and displaying the results as a set of rising and falling bars. 