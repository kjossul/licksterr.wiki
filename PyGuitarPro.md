# PyGuitarPro API Reference

## Opening a file
```python
import guitarpro as gp    
song = gp.parse(filename)
```
## Song structure
Here is a list of the objects that can be found in the song parsed by PyGuitarPRo and the various fields that could be useful (this does not intend to be a full guide to PGP, just a reference for the purpose of this project) . The list is ordered by nesting order. TODO / (?) require further investigation or documentation.
* #### `Song`
    * `album`
    * `artist`
    * `copyright` - Date of publication (?)
    * [`key`](https://pyguitarpro.readthedocs.io/en/stable/_modules/guitarpro/models.html#KeySignature)
    * `tempo`
    * `tempoName` - Genre (?)
    * `title`
    * [`tracks`](#track)
* #### `Track`
    * `channel.instrument` - Type of instrument
        * 24: Nylon string guitar
        * 25: Steel string guitar 
        * 26: Jazz Electric guitar
        * 27: Clean guitar 
        * 28: Muted guitar
        * 29: Overdrive guitar
        * 30: Distortion guitar 
    * `is12StringedGuitarTrack`
    * `isSolo`
    * [`measures`](#measure)
    * `name`
    * `strings` - A list of `GuitarString` objects that have a name, number and value indicating the pitch (?). Classical tuning is:     
`[(E5, 1, 64), (B4, 2, 59), (G4, 3, 55), (D4, 4, 50), (A3, 5, 45), (E3, 6, 40)]`
* #### `Measure`
    * `header.timeSignature` - has `numerator` and `denominator` fields
    * `marker` - It has a `name` field that indicates a section. It can be `None`.
    * `tempo.value` - Bpm of the song.
    * [`voices`](#voice)
* #### `Voice`    
    Added in GP5 / 6, for the purpose of this project is just another layer to reach a beat ([?](https://support.guitar-pro.com/hc/en-us/articles/200633461-GP6-How-can-I-type-in-two-notes-played-at-the-same-time-but-with-different-duration-values-))
    * [`beats`](#beat)
* #### `Beat`
    * `duration` - Duration object (TODO)
    * [`effect`](#beateffect)
    * [`notes`](#note)
    * `start`
* #### `Note`
    * `durationPercent` - How much of the beat the note takes in percentage (?)
    * [`effect`](#noteeffect)
    * `string` - String where the note is played
    * `type` - An enum value, possible are `Rest`, `Normal`, `Tie`, `Dead`
    * `value` - Position on the fretboard of the note
* #### `BeatEffect`
    * [`chord`](#chord)
    * `hasHarmonic`
    * `vibrato`
* #### `NoteEffect`
    * `bend`
    * `hammer`
    * `harmonic`
    * `vibrato`
* #### `Chord`
    * `name`
    * `strings` - `-1` if the string is not played
    * [`type`](https://pyguitarpro.readthedocs.io/en/stable/pyguitarpro/api.html?highlight=chordtype#guitarpro.models.ChordType)