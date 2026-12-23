# Goth Lab for Android

A goth drum machine for the phone: ready-made beats, a pattern editor and a song builder. It is the phone version of the Goth Lab PC app and uses the same beats, drum kits and song generator. It works offline and has no internet permission.

[The story](#the-story) · [Download](#download-and-install) · [Screens](#screens) · [Known limits](#known-limits-in-13) · [Changelog](CHANGELOG.md)

![Goth Lab screens](docs/screens-1.0.png)

## The story

Goth Lab wasn't the plan. It started as a guitar practice app and ended up as a drum machine on my phone.

**It began with guitar.** In late November 2026 the project was called Guitar Jam Labs: practice rooms for nine styles, from post-punk and goth to Hendrix, black metal and jazz. The idea was to pick a mood, see the chords and shapes, and play along with a band behind me. Next to the guitar rooms sat four drum labs, and one of those was goth.

**Then the drums had to be right.** In early December I wanted more goth, post-punk and coldwave rhythms, including packs based on Asylum Party and Forever Grey. The catch was that the beats came from general knowledge of each genre, not from the songs. So I handed over nine songs to be measured. The timing came out solid, but telling a kick from a snare in a finished mix was still partly a guess.

**So the app got real songs to learn from.** Tabs already say which drum plays each hit, so they were the better source. The plan was to redo every drum lab and guitar lab that way, one genre at a time. It shrank to goth and one other lab as a test, then to goth alone, as its own app. I collected 45 MIDI tabs of deathrock, gothic rock, coldwave and darkwave, and the first Goth Lab was built from them on December 6.

**That's where it derailed.** The first version had drums, a guitar riff generator and a bass line you could hide. The same night I decided it should be the best of both the drum machine and the guitar lab. Within about a day it also had:

- the whole guitar lab inside it, and a voice that learned from the vocal lines in the tabs
- a new layout that looks like a black and white tape deck
- template songs, and song parts that can each have their own key, chords, drums and band
- "Make me a song", which builds a full song from a genre, a mood and a few sliders

There was also a detour through recording software. The exports moved from LMMS to SoundCraft, then the bass plugin kept going silent there, and LMMS came back. A few days later came the "sauces", which season the guitar and bass lines with Arabic, Japanese or Chinese scales.

**And then back to the drums.** In the middle of all that, I noticed the guitar, bass and voice were fun, but the drum machine was the part I wanted most. This app is that part: the beats, the pattern editor and the song builder, in my pocket. The guitar that started it all is now an option inside the song builder.

## Download and install

**[Goth-Lab-1.3.apk](Goth-Lab-1.3.apk)** is the latest version (6 MB, Android 7 or newer). It works upright and sideways.

1. Download the APK on your phone and open it.
2. Allow installs from the app you opened it with, if Android asks.
3. Play Protect may warn you, because the app doesn't come from the Play Store.

To update, install the new APK over the old one. Uninstalling first deletes your beats and songs, so save a backup before you do that.

The older versions, [1.2](Goth-Lab-1.2.apk), [1.1](Goth-Lab-1.1.apk) and [1.0](Goth-Lab-1.0.apk), are still here too. The sound in 1.1 and 1.0 can break up on a phone. Android won't install them over a newer one.

<details>
<summary>SHA-256 checksums</summary>

- 1.3: `8a00e787e094c3f76eb245c232367cfaf082007a992b009e9195659ff4ebd88d`
- 1.2: `ac38fcdf7b0bf00687c182e81a7b063c544a811cbeb06ae2f24c0899d6536215`
- 1.1: `c71ba55b88ee09bc594b2137bfec3d362040282c0e9a39ed44491303ab28e8a9`
- 1.0: `7d3561bf6e9fe707e9c43e89bb85062ef75deeb0e208836501a8d0cce8fac0f2`
</details>

## Screens

The bar with Play, tempo (− / +) and TAP is on every screen. Tap the BPM number for swing, humanize, click and accents.

Turn the phone sideways for a wider layout. The app follows the phone's auto-rotate setting, and the beat keeps playing when you turn it.

![Goth Lab sideways](docs/screens-sideways-1.1.png)

### Beats
- **Learned** has the beats taken from the MIDI tabs: Deathrock, Gothic rock, Coldwave, Darkwave, and Waltz & odd meters. **Classic** has the older goth banks.
- Tap a pad to pick a beat. While playing, it changes at the next bar (you can change that on the Sound screen).
- **Fills:** hold a button to play the fill, and let go to return to the beat.
- **Intros, Stops, Endings:** one-bar patterns. An intro starts the beat, a stop drops the drums out for a bar, an ending plays and then stops.
- **Finger drum:** play the drums by hand. With REC on and the beat playing, your taps are written into the pattern. Undo removes the take.

### Edit
- Tap a drum in the grid, then use the big step buttons below it. Slide across them to draw several hits.
- Sideways, you edit on the grid itself. Tap a step, slide along a row to draw several, or move up and down to scroll.
- Tools: hit, accent, ghost, flam, rolls and chance.
- **New beat** makes a new pattern from the learned grooves. **Vary** makes a small change. **Undo** takes back the last edit.
- **More** has the name, meter, copy and paste, shift, clear, new fill, and back to the original.
- **Sound** changes the selected drum's sample, level, tune, decay, pan and room. The Sample menu lets any drum use any of the 112 samples in the app.

### Song
- **Make me a song** builds a whole song from a genre, mood, energy, length and other settings.
- **Templates** loads one of the ready-made songs as a new song.
- **+ Add** puts the beat selected on the Beats screen at the end of the song.
- Tap a part to change its name, beat, fill, key, chords, drums and band.
- **Band** turns guitar, bass, synth and voice on or off. They only play in songs.

### Sound
- 17 sample kits, plus synth kits. Each genre starts on a sample kit that suits it. Each genre keeps its own kit, volume and effects.
- **Export:** WAV (drums only) or MIDI (drums, plus the band for songs). Files go to `Download/Goth Lab`. On Android 9 and older, the phone asks where to save.
- **Backups:** Goth Lab on the PC and on the phone can open each other's backups. Opening one replaces what is on the phone.
- **Lighter sound:** for crackling or slowing down. It turns the reverb off, and finger drumming reacts a bit slower. The app turns it on by itself if the phone can't keep up.

## Known limits in 1.3
- The ride cymbal is a synth sound in every kit, because no ride sample is included yet. You can pick another sample for it.
- WAV export doesn't include the band.
- No melody keyboard, guitar tabs, or SoundCraft and LMMS exports. Those are in the PC app.
- The fix for sound breaking up (since 1.2) was measured on a computer and still needs confirming on a real phone.

See the [changelog](CHANGELOG.md) for what changed in each version.
