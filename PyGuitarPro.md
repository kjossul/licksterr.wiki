# PyGuitarPro API Reference

## Opening a file
```python
import guitarpro as gp    
song = gp.parse(filename)
```
## Song structure
Here is a list of the objects that can be found in the song parsed by PyGuitarPRo and the various fields that could be useful (this does not intend to be a full guide to PGP, just a reference for the purpose of this project) . The list is ordered by nesting order.
* #### `Song`
    * `key`
    * [`tracks`](#track)
* #### `Track`
    * `channel.instrument` - Type of instrument (27: 12-strings elec)
    * `is12StringedGuitarTrack`
    * `isSolo`
    * [`measures`](#measure)
    * `name`
    * `strings` - A list of `GuitarString` objects that have a name, number and value indicating the pitch (?). Classical tuning is:     
`[(E5, 1, 64), (B4, 2, 59), (G4, 3, 55), (D4, 4, 50), (A3, 5, 45), (E3, 6, 40)]`
* #### `Measure`
    * `marker` - It has a `name` field that indicates a section. It can be `None`.
    * `tempo.value` - Bpm of the song.
    * [`voices`](#voice)
* #### `Voice`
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
    * `chord`
    * `hasHarmonic`
    * `vibrato`
* #### `NoteEffect`
    * `bend`
    * `hammer`
    * `harmonic`
    * `vibrato`