# Handseal

Cast techniques with your bare hands and a webcam. Handseal tracks your fingers in the browser and turns hand signs into real-time effects that bend, light and replace the room around you.

**Live:** https://ameer-sys.github.io/handseal/

## Signs

| Technique | Sign |
|---|---|
| Hollow Purple | Point one index finger up on each hand, then touch the tips together |
| Release it | Open your hand. Push sideways as you open to aim it |
| Infinite Void | Cross your index and middle finger on one hand |
| Malevolent Shrine | Start with your hands apart, then press them together |
| Resonance | Make the rock sign (index and little finger up), then pluck the strings |
| Celadon | Hold up three fingers to call a porcelain guardian. Its hands follow yours |
| Gloam Moth | Stick out your thumb and little finger, then move your hand to lead it |
| Domain clash | Turn on **Two players**. Each person opens a domain on their half, then holds their sign to push the border |
| Close a domain | Make a fist |

## Keys

`1` to `7` cast each technique (`7` plays a scripted clash), `Esc` closes a domain, `R` records, `M` mutes, `F` goes full screen, `D` shows what the tracker sees.

## How it works

- **Hand tracking:** MediaPipe Hand Landmarker gives 21 points per hand. Plain geometry on those points decides which sign you are making.
- **Body cut-out:** MediaPipe Selfie Segmenter keeps you in front while the background is replaced.
- **Eyes:** MediaPipe Face Landmarker finds your irises. Infinite Void lights them blue and Malevolent Shrine turns them red and Resonance turns them gold. Blinking puts the glow out, and your hands pass in front.
- **Effects:** WebGL 2 shaders for space distortion, lighting, the void and the shrine, plus GPU-drawn particles and bloom.
- **Resonance:** an original domain. Fingertips that cross a string pluck it, and the plate behind you redraws its sand pattern using the Chladni plate equation.
- **Celadon:** an original character, a jar-headed porcelain guardian lit from inside like a kiln. It is drawn and shaded entirely in the fragment shader and assembles itself from Voronoi pieces.
- **Gloam Moth:** an original creature, drawn entirely in the shader, that rises behind you and follows your hand.
- **Domain clash:** tracks four hands and two faces, and gives each half of the picture its own domain.
- **Replays:** two overlapping recorders keep the last few seconds, so every move becomes a vertical clip that starts before the move did.
- **Sound:** synthesised live with the Web Audio API. There are no audio files.

Video is processed on your device and never uploaded. The tracking models download when the camera starts.

## Run it locally

```bash
git clone https://github.com/Ameer-sys/handseal
cd handseal
python -m http.server 8000
```

Then open http://localhost:8000 in Chrome. Sensitivity settings are in `CFG` at the top of the script in `index.html`.

## Credit

An unofficial fan project inspired by *Jujutsu Kaisen* by Gege Akutami. All visuals and sounds here are original. Not affiliated with or endorsed by the rights holders.
