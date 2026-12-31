# Riff

A personal guitar practice web app: keep the tabs and chords of songs you like, warm up with scales, then play a song.

**Version:** alpha 2.4

**Open it:** https://valeriapetit.github.io/riff/

## What it does
- **Songs:** paste tabs or chords as plain text, or open a .txt file. Chords, tab lines and section headers get their own colours.
- **Practice view:** big readable text, tap the song to start or stop auto-scroll, speed slider, click track with tempo, text size.
- **Warm-up:** pick scales (finger warm-up 1-2-3-4, E minor pentatonic, A minor pentatonic, C major, G major). The note to play lights up in time with the click, with a 4-beat count-in and an optional +5 BPM each round. Then it opens your song.
- **Log:** week strip, streak and minutes. Leaving a song after a minute or more logs it on its own.
- **My playlist:** put songs in order and Play all, song to song.
- **Tuner:** tap a string to hear its note, or let Riff listen through the microphone.
- **Backup:** copy your songs as text and paste them back to restore.
- **Follow along:** a coral reading line marks where to read. Tap any line to start scrolling from it, tap again to pause. Songs that name their parts (Verse, Chorus) get jump buttons.
- **Song player:** paste a Spotify song link when you edit a song and a small Spotify player shows above the tab. Press play and the tab scrolls; pause the song and it stops. The player comes from Spotify, so it may only play 30-second previews unless you are signed in to Spotify in that browser. Riff only stores the song ID.
- **Full songs with Spotify:** sign in to Spotify (Premium needed) and Riff plays the whole song in your Spotify app, then follows it: play scrolls the tab, pause stops it. You make your own free app at developer.spotify.com and paste its Client ID once. Riff uses Spotify's sign-in with no secret, and keeps the sign-in only on your device. It is never put in backups. Spotify's developer mode lets up to five people use one Client ID.
- **Where it plays:** the pill next to Song shows the device the song plays on, like your iPad. On an iPad or phone, Riff picks that device's own Spotify app the first time; otherwise it asks. Tap the pill to switch. Riff never moves your music to another device by itself.
- **Each device signs in once:** the Spotify sign-in stays on the device where you made it. On a signed-in device, tap the Spotify pill and send yourself the sign-in link: opening it on your iPad or phone skips the setup steps and leaves one Sign in button. Spotify only lists a device while its Spotify app is open, so the device list refreshes by itself every few seconds while it is open.
- **Home screen:** Riff can sit on your iPad or iPhone home screen with its own guitar-pick icon and open full screen. The steps are at the bottom of the main screen. A home-screen Riff keeps its own songs, so move them over once with Back up or restore.
- **Find a song and paste it:** type any song in the Find a song box on the home screen and Riff opens a Google search for its guitar tab (Google's own AI answer shows there too). Copy the tab, come back and tap Paste: Riff cleans it up (bold headings become parts like [Verse], inline chords like [G]word go above the lyrics, site menus are dropped), shows a preview with the title and artist filled in, and saves it in one tap. Riff never downloads tabs by itself, and pasted tabs stay on your device.
- **Terms and privacy:** the footer links to a plain Conditions · Terms page (French first, then English) and to a bilingual Privacy form. Nothing to accept before using Riff.
- **Key and capo:** the Key pill on a song moves the chords up or down, or shows the shapes to play with a capo (same sound, easier shapes). Riff can suggest the easiest capo fret. Only the chords on screen change; your saved tab stays as written, and tab lines with fret numbers don't move.
- **Loop a part:** on songs with parts like [Verse] or [Chorus], tap Loop at the start of the part buttons and the part you are on repeats while it scrolls. Tap another part to loop that one, or Loop again to stop. The Spotify song pauses while you loop, because it can't jump back with the tab; the click keeps going.
- **More warm-ups:** five more scales (A minor pentatonic positions 2 and 3, A blues, A natural minor, E major) and six chord change drills (Em and G, C and G, G and D, Am and C, D and A, G C D). A drill shows the chord shapes, switches on beat 1 of every bar for 8 bars a round, and warns you a beat before the change.
- **Play along:** on songs with tab lines (e|---0---), the Play along button opens a note lane of our own design: each note slides toward a line on its string, in time with the click, after four count-in clicks. It starts from the part you are reading, and − and + change the speed. Tabs don't store rhythm, so notes are spaced the way they are written. Listening to your guitar and scoring hits needs the amp adapter (RIFF-15) and is not built.
- **Backing track:** in Edit, choose an audio file you own, like a backing track or a song with the guitar removed using free open-source stem separation on a computer. A Track player shows on the song: play starts the tab scrolling, tapping the tab pauses both, and 1x, 0.75x and 0.5x keep the pitch. The file stays on this device only and is never in backups.
- **Amp:** plug a guitar cable into the iPhone or iPad, wear headphones and tap Amp. Five sounds named by style (Clean, Warm crunch, Punk crunch, 90s grunge fuzz, 60s fuzz) with Drive, Tone and Volume, all made in the browser with Web Audio. The amp keeps running while you practice. If Riff only hears the built-in microphone, it stays silent to avoid a squeal. Browser audio can add a small delay.
- **Amp with a guitar cable:** Riff picks the guitar cable as the input, never AirPods or the built-in microphone, and switches by itself if the cable is plugged in after the amp is on. An Input menu shows when there is more than one input. A signal meter shows whether the guitar is coming in, with a hint if it's silent or too loud. Clean is the starting sound. You can listen on the speaker or in AirPods; Bluetooth adds a delay.
- **In-ear click:** turn on Click and the tab starts with a big 1, 2, 3, 4 count-in, then the click keeps going over the song with its own volume slider. Tap Click on the first beat of a bar to line it up with the song.
- **Chord cues (Tap along):** tap Chords, play the song once and tap each chord as it changes. After that, Riff shows the chord you're on and the next one, big, a beat before it comes. Cues are saved only on your device.
- **Voice guide track:** during Tap along you can also record your voice, like counting 1, 2, 3, 4 or calling the changes. It plays back in time with the song, with its own volume. Wear headphones while recording. The recording stays only on your device and is never in backups.
- **YouTube lessons:** paste a YouTube lesson link when you edit a song and the video shows above the tab, with 0.5x and 0.75x speed. It plays from YouTube's privacy-enhanced player (youtube-nocookie.com), and Riff only stores the video ID.
- **Build from lesson:** opens a blank tab with Intro, Verse and Chorus parts to fill in while the lesson plays. Numbers typed on a tab line replace the dashes, so the lines stay straight. Stamp line saves the lesson's time on a line, like [1:23]; in the song, tap that time to jump the lesson there.
- **Song packs:** paste a pack of songs in the same box to add them to your playlist. Your own songs stay, and songs you already have are skipped. Packs are made privately and are never stored in this repo.

## Privacy
Everything stays in the browser on your device (localStorage). No account, no tracking, no server.
Only a self-written demo song is included. Bring your own tabs.

## Tech
One HTML file, no libraries, no build step. Click track uses the Web Audio API. Screen stays awake with the Wake Lock API where the browser allows it.

## License

The code is under the MIT License (see LICENSE). The names Riff, its logo and its design stay Valeria Petit's. Song tabs are not part of this repository.

## When the terms change

1. Update terms.html and its "last updated" date (and the terms-version tag at the top).
2. In terms-changes.json, set "version" to that date (YYYY-MM-DD) and write 1 to 3 short lines in "fr" and "en".

Riff then shows a small card once, with a link to the full terms and an OK. Nothing to accept. A first visit saves the date quietly and shows nothing.
