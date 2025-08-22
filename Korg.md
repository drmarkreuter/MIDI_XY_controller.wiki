# Volca

## Keys

Parameter | CC | range | Orientation |
---|---|---|---|
Expression | 11 | 0-127 | 0-based. 
Voice | 40 | 0-127 | 0-based. The values correspond to different voice modes: 0-12 (Poly), 13-37 (Unison), 38-62 (Octave), 63-87 (Fifth), 88-112 (Unison ring), 113-127 (Poly ring).
Octave | 41 | 0-127 | 0-based. The values correspond to different octave settings: 0-21 (32'), 22-43 (16'), 44-65 (8'), 66-87 (4'), 88-109 (2'), 110-127 (1').
Portamento | 5 | 0-127 | 0-based.
Detune | 42 | 0-127 | 0-based.
VCO EG depth | 43 | 0-127 | 0-based.
Cutoff | 44 | 0-127 | 0-based.
VCF EG intensity | 45 | 0-127 | 0-based.
Rate (LFO) | 46 | 0-127 | 0-based.
Pitch intensity (LFO) | 47 | 0-127 | 0-based.
Cutoff intensity (LFO) | 48 | 0-127 | 0-based.
Attack (EG) | 49 | 0-127 | 0-based.
Decay/release (EG) | 50 | 0-127 | 0-based.
Sustain (EG) | 51 | 0-127 | 0-based.
Delay time | 52 | 0-127 | 0-based.
Delay feedback | 53 | 0-127 | 0-based.

## FM2

Parameter | CC |
|---|---|
Transpose | 40
Velocity | 41
Modulator attack | 42
Modulator decay | 43
Carrier attack | 44
Carrier decay | 45
LFO rate | 46
LFO pitch depth | 47
Algorithm | 48
Arpeggiator type | 48
Arpeggiator div | 50
Reverb | 91
Chorus | 93

[Korg Volca FM2](https://cdn.korg.com/us/support/download/files/38bf877e063858210403554ec502efac.pdf?response-content-disposition=inline%3Bfilename%2A%3DUTF-8%27%27volca-fm2_MIDI_Chart_E.pdf&response-content-type=application%2Fpdf%3B)

## Bass
Parameter | CC |
|---|---|
Slide Time | 5
Expression | 11 
Octave | 40 
LFO Rate | 41 
LFO Intensity | 42 
VCO Pitch 1 | 43 
VCO Pitch 2 | 44 
VCO Pitch 3 | 45 
EG Attack | 46 
EG Decay/Release | 47 
Cutoff EG Intensity | 48 
Gate Time | 49 

## Sample
Parameter | CC |
|---|---|
LEVEL | 7
PAN | 10
SAMPLE START POINT | 40
SAMPLE LENGTH | 41
HI CUT | 42
SPEED | 43
PITCH EG INT | 44
PITCH EG ATTACK | 45
PITCH EG DECAY | 46
AMP EG ATTACK | 47
AMP EG DECAY | 48

## Kick

## Beats

# NTS1

Manufacturer | Device | Section | Parameter Name | Parameter Description | CC MSB | CC LSB | CC Min Value | CC Max Value | NRPN MSB | NRPN LSB | NRPN Min Value | NRPN Max Value | Orientation | Notes | Usage
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
KORG | NTS-1 | Envelope Generator | Type | Selects the amplitude EG type | 14 |   | 0 | 127 |   |   |   |   | 0-based |   | 0: ADSR; 25: AHR; 50: AR; 75: AR loop; 127: Open
KORG | NTS-1 | Envelope Generator | Attack | Sets the time required for the EG to reach its maximum level once a note is played | 16 |   | 0 | 127 |   |   |   |   | 0-based |   |  
KORG | NTS-1 | Envelope Generator | Release | Sets the time required for the EG to reach 0 once a note has ended | 19 |   | 0 | 127 |   |   |   |   | 0-based |   |  
KORG | NTS-1 | Tremolo | Depth |   | 20 |   | 0 | 127 |   |   |   |   | 0-based |   |  
KORG | NTS-1 | Tremolo | Rate |   | 21 |   | 0 | 127 |   |   |   |   | 0-based |   |  
KORG | NTS-1 | Oscillator | LFO Rate |   | 24 |   | 0 | 127 |   |   |   |   | 0-based |   |  
KORG | NTS-1 | Oscillator | LFO Depth |   | 26 |   | 0 | 127 |   |   |   |   | 0-based |   |  
KORG | NTS-1 | Modulation | Time |   | 28 |   | 0 | 127 |   |   |   |   | 0-based |   |  
KORG | NTS-1 | Modulation | Depth |   | 29 |   | 0 | 127 |   |   |   |   | 0-based |   |  
KORG | NTS-1 | Delay | Time |   | 30 |   | 0 | 127 |   |   |   |   | 0-based |   |  
KORG | NTS-1 | Delay | Depth |   | 31 |   | 0 | 127 |   |   |   |   | 0-based |   |  
KORG | NTS-1 | Delay | Mix |   | 33 |   | 0 | 127 |   |   |   |   | 0-based |   |  
KORG | NTS-1 | Reverb | Time |   | 34 |   | 0 | 127 |   |   |   |   | 0-based |   |  
KORG | NTS-1 | Reverb | Depth |   | 35 |   | 0 | 127 |   |   |   |   | 0-based |   |  
KORG | NTS-1 | Reverb | Mix | Sets the dry/wet balance of the effect | 36 |   | 0 | 127 |   |   |   |   | Centered |   |  
KORG | NTS-1 | Filter | Type | Selects the filter type | 42 |   | 0 | 127 |   |   |   |   | 0-based |   | 0: Lowpass-2pole; 18: Lowpass-4 pole; 36: Bandpass-2pole; 54: Bandpass-4pole; 72: Highpass-2 pole; 90: Highpass-4pole; 127: Off
KORG | NTS-1 | Filter | Cutoff | Sets the cutoff frequency altering the brightness of the sound | 43 |   | 0 | 127 |   |   |   |   | 0-based |   |  
KORG | NTS-1 | Filter | Resonance | Adds emphasis to the overtones occurring at the cutoff frequency | 44 |   | 0 | 127 |   |   |   |   | 0-based |   |  
KORG | NTS-1 | Filter | Sweep Depth |   | 45 |   | 0 | 127 |   |   |   |   | Centered |   | 0~62: Cutoff depth (up); 63: None; 64~127: Cutoff depth (down)
KORG | NTS-1 | Filter | Sweep Rate | Sweep rate: F0.0-F30.0; Sets the cutoff sweep frequency | 46 |   | 0 | 127 |   |   |   |   | 0-based |   |  
KORG | NTS-1 | Oscillator | Type |   | 53 |   | 0 | 127 |   |   |   |   | 0-based | Comes preloaded with user oscillator "Waves" | 0: Sawtooth; 25: Tri; 50: Square; 75: VPM; 127: Waves (User)
KORG | NTS-1 | Oscillator | Shape | Amount of wave-shaping applied | 54 |   | 0 | 127 |   |   |   |   | 0-based |   |  
KORG | NTS-1 | Oscillator | Alt |   | 55 |   | 0 | 127 |   |   |   |   | 0-based |   |  
KORG | NTS-1 | FX | Modulation type |   | 88 |   | 0 | 127 |   |   |   |   | 0-based |   | 0: Off; 25: Chorus; 50: Ensemble; 75: Phase; 127: Flanger
KORG | NTS-1 | FX | Delay type |   | 89 |   | 0 | 127 |   |   |   |   | 0-based |   | 0: Off; 21: Stereo; 42: MNono; 63: Ping pong; 84: Highpass; 127: Tape
KORG | NTS-1 | FX | Reverb type |   | 90 |   | 0 | 127 |   |   |   |   | 0-based |   | 0: Off; 21: Hall; 42: Plate; 63: Space; 84: Riser; 127: Submarine
KORG | NTS-1 | Arpeggiator | Pattern | ARP pattern length | 117 |   | 0 | 127 |   |   |   |   | 0-based |   | 0: Up; 12: Down; 24: Up-down; 36: Down-up; 48: Conv; 60: Div; 72: Conv-div; 84: Div-conv; 96: Rand; 127: Stoch
KORG | NTS-1 | Arpeggiator | Intervals |   | 118 |   | 0 | 127 |   |   |   |   | 0-based |   | 0: Oct; 21: Maj; 42: Sus; 63: Aug; 84: Min; 127: Dim
KORG | NTS-1 | Arpeggiator | Length |   | 119 |   | 0 | 127 |   |   |   |   | 0-based |   |  


[Korg NTS1](https://midi.guide/d/korg/nts-1/)

## Wavestation
Parameter | CC |
---|--- |
Mod Wheel | 01 |
Joystick X | 16 |
Joystick Y | 17 |

