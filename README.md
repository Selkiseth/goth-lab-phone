# Goth Lab for Android

A goth drum machine for the phone: ready-made beats, a pattern editor and a song builder. It is the phone version of the Goth Lab PC app and uses the same beats, drum kits and song generator. It works offline and has no internet permission.

![Goth Lab screens](docs/screens-1.0.png)

## Download and install

**[Goth-Lab-1.0.apk](Goth-Lab-1.0.apk)** (5.9 MB, Android 7 or newer)

1. Download the APK on your phone and open it.
2. Allow installs from the app you opened it with, if Android asks.
3. Play Protect may warn you, because the app doesn't come from the Play Store.

To update, install the new APK over the old one. Uninstalling first deletes your beats and songs, so save a backup before you do that.

SHA-256: `7d3561bf6e9fe707e9c43e89bb85062ef75deeb0e208836501a8d0cce8fac0f2`

## Screens

The bar with Play, tempo (− / +) and TAP is on every screen. Tap the BPM number for swing, humanize, click and accents.

### Beats
- **Learned** has the beats taken from the MIDI tabs: Deathrock, Gothic rock, Coldwave, Darkwave, and Waltz & odd meters. **Classic** has the older goth banks.
- Tap a pad to pick a beat. While playing, it changes at the next bar (you can change that on the Sound screen).
- **Fills:** hold a button to play the fill, and let go to return to the beat.
- **Intros, Stops, Endings:** one-bar patterns. An intro starts the beat, a stop drops the drums out for a bar, an ending plays and then stops.
- **Finger drum:** play the drums by hand. With REC on and the beat playing, your taps are written into the pattern. Undo removes the take.

### Edit
- Tap a drum in the grid, then use the big step buttons below it. Slide across them to draw several hits.
- Tools: hit, accent, ghost, flam, rolls and chance.
- **New beat** makes a new pattern from the learned grooves. **Vary** makes a small change. **Undo** takes back the last edit.
- **More** has the name, meter, copy and paste, shift, clear, new fill, and back to the original.
- **Sound** changes the selected drum's level, tune, decay, pan and room.

### Song
- **Make me a song** builds a whole song from a genre, mood, energy, length and other settings.
- **Templates** loads one of the ready-made songs as a new song.
- **+ Add** puts the beat selected on the Beats screen at the end of the song.
- Tap a part to change its name, beat, fill, key, chords, drums and band.
- **Band** turns guitar, bass, synth and voice on or off. They only play in songs.

### Sound
- 17 sample kits, plus synth kits. Each genre keeps its own kit, volume and effects.
- **Export:** WAV (drums only) or MIDI (drums, plus the band for songs). Files go to `Download/Goth Lab`. On Android 9 and older, the phone asks where to save.
- **Backups:** Goth Lab on the PC and on the phone can open each other's backups. Opening one replaces what is on the phone.
- **Smoother sound:** turn it on if you hear crackling. Finger drumming reacts a bit slower.

## Known limits in 1.0
- Upright only.
- WAV export doesn't include the band.
- No melody keyboard, guitar tabs, or SoundCraft and LMMS exports. Those are in the PC app.
- Tested in a phone-sized browser, not yet on a real phone.

See [CHANGELOG.md](CHANGELOG.md) for the version history.
