# Top Shelf Hockey

A controller hockey game for Windows. Play alone, or online with friends: on the ice, in the stands or as a referee.

**[Download Top Shelf Hockey](https://github.com/JHyde8/top-shelf-hockey/releases/latest/download/Top-Shelf-Hockey.exe)**, then open the file.

- Windows may say the publisher is unknown, because the program is not signed. Choose **More info**, then **Run anyway**.
- After that the game updates itself. Your level, character and Puck Bucks are kept.
- Works with Xbox and PlayStation controllers, or a keyboard.

## Sound credits


Everything except the whistle, the goal horn, the anthem and the clubs' songs comes from the FSD50K dataset (zenodo.org/records/4060432), a published collection of Freesound recordings. `tools/build-sounds.py` trims, filters, layers and loops them, so most files here mix several recordings. Numbers are Freesound IDs.

### National anthem

| Artist | Recording | |
|---|---|---|
| **Kendall Robbins** | The Star-Spangled Banner, sung before every game (anthem.mp3) | Recorded by her and used in this game. It is not public domain or Creative Commons: ask before using it anywhere else |

### Credit required

| Author | Recordings | Licence |
|---|---|---|
| Aiwha | Hit(s) on wood: 190020, 190023, 190024, 190025, 190027 | CC BY 3.0 (creativecommons.org/licenses/by/3.0) |
| Quistard | Football Crowd - Near miss, Southampton vs Hull: 237675, 237682, 237683, 237684 | CC BY 3.0 |
| MaxDemianAGL | Body_impact_wood.aiff: 183602 | CC BY 3.0 |
| YleArkisto | Ice hockey, buzzer at the end of the period, audience shouting (WC tournament 1997, Helsinki): 361537 | CC BY 3.0 |
| WeenyBeany | horn1.ogg, Sound of American Train Horn Nathan Airchime K5LA (Wikimedia Commons) | CC BY 4.0 (creativecommons.org/licenses/by/4.0) |

### Public domain (CC0), thanks to

- producerdan: Hockey - Huge Body Check Hit Into Boards, 161996
- Sclolex 210536; casemundy 330523; TylerAM 389665; Adam_N 330963
- ldezem 386116, 386119, 386122, 386222, 386226
- FoolBoyMedia: Crowd Cheer, 397434
- newagesoup 348243, 348244, 369088, 369092, 369103, 369107, 369123, 369132
- adcbicycle 13981, 13986
- jhumbucker: Door pounding - increasing intensity, 250539
- SpliceSound: whistle.wav, referee-whistle-blow-gymnasium, 218318

### Made for the game

- boo: made from tones and noise by `tools/build-boo.py`. Apart from the singer of the anthem no voices were added to the game: what is left of people is the recorded crowds above.
