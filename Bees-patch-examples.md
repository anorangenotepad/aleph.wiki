# Introduction
Patches I create/modify for the bees app are contained in the following sections. I will try to keep formatting/style consitent.


## Sequential switch

### Overview
sequential swtich similar to 2hp switch, or (simplified version of) RYO paths

### Video
[monome aleph switch/mute and sequential switch-like patch](https://youtu.be/GDj1TQiyYhw)

### Flow
<pre><code>METRO  -> TOG (sends 1) -> ACCUM (1,2,3,4) -> Y4/A -> IS (trigger on 1) -> chanSwitch0 (bool)  
(CV    ->)                                    Y4/B -> IS (trigger on 2) -> chanSwitch1 (bool)
(SW[1] ->)                                    Y4/C -> IS (trigger on 3) -> chanSwitch2 (bool)
                                              Y4/D -> IS (trigger on 4) -> chanSwitch3 (bool)</code></pre>
### DSP module
<pre><code>mix_switch</code></pre>

### Operators
default set not included

<pre><code>012.TOG
013.ACCUM
014.IS
015.IS
016.IS
017.IS
018.Y4(Split 4)
019.METRO</code></pre>

### Outputs
only outputs assigned/related to the patch are shown

<pre><code>007.SW4/VAL    -> 012.TOG.BANG
010.CV-IN/VAL0 -> 012.TOG/BANG
012.TOG/VAL    -> 013.ACCUM/INC
013.ACCUM/VAL  -> 018.Y4/X
014.IS/EQ      -> 016.chanSwitch0
015.IS/EQ      -> 017.chanSwitch1
016.IS/EQ      -> 018.chanSwitch2
017.IS/EQ      -> 019.chanSwitch3
018.Y4/A       -> 014.IS/A
018.Y4/B       -> 014.IS/A
018.Y4/C       -> 014.IS/A
018.Y4/D       -> 014.IS/A
019.METRO/TICK -> 012.TOG/BANG</code></pre>

### Inputs
only ins assigned/related to patch shown

<pre><code>010.CV-IN/ENABLE	1
010.CV-IN/MODE		1
012.TOG/MUL		1
013.ACCUM/VAL		1
013.ACCUM/MIN		1
013.ACCUM/MAX		4
013.ACCUM/WRAP		1
014.IS/B		1
015.IS/B		2
016.IS/B		3
017.IS/B		4
018.Y4/X		1
019.METRO/ENABLE	1
019.METRO/PERIOD      125
019.METRO/VAL		1</code></pre>

## Envelope (looping & trigger)

### Overview
- Basic envelope ported from Ardcore project. Has looping and trigger mode with below bees settings. 
- VERY long rise and fall possible (probably good to keep fallSetting set to low value...)

### Video
[monome aleph envelope generator (and basic considerations for working with CV)](https://youtu.be/zyVkNzhKs64)

### Flow
<pre><code>SW[1] ->  METRO  -> TOG (and/or SW[2]) -> cvSwitch (bool) -> riseSetting -> fallSetting -> CV[0] (out)</code></pre>

### DSP module
<pre><code>dacs_env</code></pre>


### Outputs
only outputs assigned/related to the patch are shown

<pre><code>000.ENC/VAL    -> 012.METRO/PER
001.ENC/VAL    -> 009.riseSetting
002.ENC/VAL    -> 010.fallSetting
004.SW1/VAL    -> 012.METRO/ENA
005.SW2/VAL    -> 008.cvSwitch
012.METRO/TICK -> 013.TOG/BANG
013.TOG/VAL    -> 008.cvSwitch</code></pre>

### Inputs
only ins assigned/related to patch shown

<pre><code>000.ENC/MIN            50
000.ENC/STEP           10
004.SW1/TOG             1
012.METRO/VAL           1
011.envAdjust           0 (not used...)</code></pre>


## Midi input check (basic utility)

### Overview
- A quick and easy way to confirm that Midi values from a controller are being received/recognized by Aleph 
- Plugging in the device after Aleph has been powered on seems to work best (prevents errors with `BIGNUM` display, and Midi recognition).
- Aleph appears to support 'hot-swap', but (as stated above) better to plug in device after powering Aleph on.
- For more info on Midi device set-up (`MIDICC/CHAN`, `MIDICC/NUM`), please refer to the [Midi section of this Wiki](https://github.com/anorangenotepad/aleph/wiki#midi)
- While this patch uses `BIGNUM`, it is also possible to use other visual display ops like `BARS8`

### Video
...hopefully soon!

### Flow
<pre><code>Midi controller ->  MIDICC  -> BIGNUM (screen display)</code></pre>

### DSP module*
<pre><code>waves</code></pre>
* Really does not matter, as just confirming Midi recognition

### Outputs
only outputs assigned/related to the patch are shown

<pre><code>012.MIDICC/VAL    -> 013.BIGNUM/VAL</code></pre>

### Inputs
only ins assigned/related to patch shown

<pre><code>012.MIDICC/CHAN        -1
012.MIDICC/NUM          1
013.BIGNUM/ENABLE       1
013.BIGNUM/PERIOD      50
013.BIGNUM/VAL          0
013.BIGNUM/X            0
013.BIGNUM/Y            0</code></pre>


## Random clocks and values

### Overview
- Bees op network for getting a clock with random timings and sending random values
- Works great with fmsynth (I used that for the video) or waves.
- Could be a less convoluted way to do a similar thing(?)

### Video
[monome aleph bees op network: random clock and values (no talking)](https://youtu.be/KGCakC6YA_U)

### Flow
<pre><code>METRO -> RAND -> METRO -> RAND -> SPLIT -> MUL -> hz1 (on waves) 
                                           DIV -> hz0 (on waves) </code></pre>
### DSP module
<pre><code>fmsynth
waves</code></pre>

### Operators
default set not included

<pre><code>012.METRO
013.RAND
014.METRO
015.RAND
016.MUL
017.Y (Split 2)
018.DIV
</code></pre>

### Outputs
only outputs assigned/related to the patch are shown

<pre><code>012.METRO/TICK -> 013.RAND/TRIG
013.RAND/VAL   -> 014.METRO/PERIOD
014.METRO/TICK -> 015.RAND/TRIG
015.RAND/VAL   -> 016.MUL/A
016.MUL/VAL    -> 017.Y/X
017.Y/A        -> 072.hz1
017.Y/B        -> 018.DIV/A
018.DIV/VAL    -> 066.wave1</code></pre>

### Inputs
only ins assigned/related to patch shown

<pre><code>012.METRO/ENABLE	  1
012.METRO/PERIOD	136
012.METRO/VAL		  1
013.RAND/MIN		 97
013.RAND/MAX		333
013.RAND/TRIG		  ? (012.METRO/TICK)
013.RAND/SEED		  0
014.METRO/ENABLE	  1
014.METRO/PERIOD	  ? (013.RAND/VAL)
014.METRO/VAL		  1
015.RAND/MIN		 56
015.RAND/MAX		289
015.RAND/TRIG		  ? (014.METRO/TICK)
015.RAND/SEED		111
016.MUL/A		  ? (015.RAND/VAL)
016.MUL/B		 82
016.MUL/TRIG		  0
017.Y/X			  ? (016.MUL/VAL)
018.DIV/A		  ? (017.Y/B)
018.DIV/B		  4
018.DIV/TRIG		  0</code></pre>


## Teletype Studies #5-like patch

### Overview
- Most of the functionality... but decided to try using all bees operators instead of separate scenes
- Also made some other changes for fun

### Video
[monome aleph bees op network: monome teletype study #5...mostly (no talking)](https://youtu.be/0k_7UWiluoE)

### Flow
<pre><code>... too complicated! (May create an image.)</code></pre>

### DSP module
<pre><code>waves</code></pre>

### Operators
default set not included

<pre><code>012.METRO
013.SUB
014.ACCUM
015.LIST16
016.MUL
017.Y
018.Y
019.ADD
020.LIST2
021.GATE
022.ADD
023.Y4
024.ADD
025.LIST2
026.Y
027.RAND
028.SUB
029.SUB
030.ADD
</code></pre>

### Outputs
only outputs assigned/related to the patch are shown

<pre><code>004.SW1/VAL	-> 018.Y/X
005.SW2/VAL	-> 023.Y4/X
006.SW3/VAL	-> 026.Y/X
007.SW4/VAL	-> 030.ADD/A
012.METRO/TICK	-> 013.SUB/A
013.SUB/DIFF	-> 014.ACCUM/INC
014.ACCUM/VAL	-> 015.LIST16/IN
015.LIST16/VAL	-> 016.MUL/A
016.MUL/VAL	-> 017.Y/X
017.Y/A		-> 073.hz0
017.Y/B		-> 022.ADD/A
018.Y/A		-> 021.GATE/GATE
018.Y/B		-> 019.ADD/A
019.ADD/SUM	-> 020.LIST2/IND
020.LIST/VAL	-> 068.amp1
021.GATE/GATED	-> 072.hz1
022.ADD/SUM	-> 021.GATE/VAL
023.Y4/A	-> 028.SUB/A
023.Y4/B	-> 013.SUB/B
023.Y4/C	-> 024.ADD/A
023.Y4/D
024.ADD/SUM	-> 025.LIST2/IND
025.LIST2/VAL	-> 022.ADD/B
026.Y/A		-> 027.RAND/TRIG
026.Y/B		-> 028.SUB/A
027.RAND/VAL	-> 014.ACCUM/MAX
028.SUB/DIF	-> 025.LIST2/IND
029.SUB/DIF	-> 020.LIST2/IND
030.ADD/SUM	-> 015.LIST16/I7</code></pre>

### Inputs
only ins assigned/related to patch shown

<pre><code>004.SW1/TOG		  0
004.SW1/MUL		  1
005.SW2/TOG		  0
005.SW2/MUL		  1
006.SW3/TOG		  0
006.SW3/MUL		  1
007.SW4/TOG		  0
007.SW4/MUL		  1
012.METRO/ENABLE	  1
012.METRO/PERIOD	487
012.METRO/VAL		  1
013.SUB/A		  1
013.SUB/B		  0
013.SUB/TRIG		  0
014.ACCUM/INC		  1
014.ACCUM/VAL		  7
014.ACCUM/MIN		  2
014.ACCUM/MAX		  7
014.ACCUM/WRAP		  1
015.LIST16/INDEX	  7
015.LIST16/I0		  0
015.LIST16/I1		  0
015.LIST16/I2		  0
015.LIST16/I3		  4
015.LIST16/I4		  9
015.LIST16/I5		 10
015.LIST16/I6		 14
015.LIST16/I7		 16
015.LIST16/I8		 13
015.LIST16/I9		  9
015.LIST16/I10		  0 (same for all from I10 - I15)
016.MUL/A		 16
016.MUL/B	       1024
017.Y/X			  0
018.Y/X			  0
019.ADD/A		  0
019.ADD/B		  1
020.LIST2/INDEX		  1
020.LIST2/I0	       3759
020.LIST2/I1	      24799
021.GATE/VAL	      19456
021.GATE/GATE		  0
021.GATE/STORE		  0
022.ADD/A	      16384
022.ADD/B	       3072
022.ADD/TRIG		  0
023.Y4/X		  0
024.ADD/A		  0
024.ADD/B		  1
024.ADD/TRIG		  0
025.LIST2/INDEX		  0
025.LIST2/I0	       3072
025.LIST2/I1		  0
026.Y/X			  0
027.RAND/MIN		  6
027.RAND/MAX		 10
027.RAND/TRIG		  0
027.RAND/SEED		111
028.SUB/A		  0
028.SUB/B		  1
029.SUB/A		  0
029.SUB/B		  1
029.SUB/TRIG		  0
030.ADD/A		  0
030.ADD/B		 16
030.ADD/TRIG		  0
000.amp0Slew	    0.12504
001.amp1Slew	    1.87711
002.hz0Slew         0.24615
003.hz1Slew         0.52940
053.fwet1	       -inf
066.wave1           0.05935
067.wave0           0.19756
068.amp1          -14.61845
069.amp0           -8.92372</code></pre>


## multi_voice demo patch

### Overview
- Basic bees op network for fading voices in and out


### Video
[monome aleph basic oscillator(s) (aleph/dsp)](https://youtu.be/gEVyOalrGxA)

### Flow
<pre><code>...too complicated, maybe need an image </code></pre>

### DSP module
<pre><code>multi_voice</code></pre>

### Operators
default set not included

<pre><code>012.METRO
013.ACCUM
014.Y4
015.DELAY
016.IS
017.SUB
018.ADD
019.DELAY
020.IS
021.SUB
022.ADD
023.DELAY
024.IS
025.SUB
026.ADD
027.DELAY
028.IS
029.SUB
030.ADD
031.LIST2
</code></pre>

### Outputs
only outputs assigned/related to the patch are shown

<pre><code>004.SW1/VAL	-> 012.METRO/ENABLE
005.SW2/VAL	-> 031.LIST2/IND
012.METRO/TICK	-> 013.ACCUM/INC
013.ACCUM/VAL	-> 014.Y4/X
014.Y4/A	-> 015.DELAY/VAL
014.Y4/B	-> 019.DELAY/VAL
014.Y4/C	-> 023.DELAY/VAL
014.Y4/D	-> 027.DELAY/VAL
015.DELAY/VAL	-> 016.IS/A
016.IS/GT	-> 017.SUB/A
016.IS/LT	-> 018.ADD/A
017.SUB/DIF	-> 011.sawLevel
018.ADD/SUM	-> 011.sawLevel
019.DELAY/VAL	-> 020.IS/A
020.IS/GT	-> 021.SUB/A
020.IS/LT	-> 022.ADD/A
021.SUB/DIF	-> 015.sqrLevel
022.ADD/SUM	-> 015.sqrLevel
023.DELAY/VAL	-> 024.IS/A
024.IS/GT	-> 025.SUB/A
024.IS/LT	-> 026.ADD/A
025.SUB/DIF	-> 019.sinLevel
026.ADD/SUM	-> 019.sinLevel
027.DELAY/VAL	-> 028.IS/A
028.IS/GT	-> 029.SUB/A
028.IS/LT	-> 030.ADD/A
029.SUB/DIF	-> 023.triLevel
030.ADD/SUM	-> 023.triLevel
031.LIST2/VAL	-> 008.sawHz</code></pre>

### Inputs
only ins assigned/related to patch shown

<pre><code>004.SW1/TOG		     1
004.SW1/MUL		     1
005.SW2/TOG		     0
005.SW2/MUL		     1
012.METRO/ENABLE	     1
012.METRO/PERIOD	   250
012.METRO/VAL		     1
013.ACCUM/INC		     1
013.ACCUM/VAL		    49 (49 just the current metro value at pause)
013.ACCUM/MIN		     1
013.ACCUM/MAX		    60
013.ACCUM/WRAP		     1
014.YX/4		    49
015.DELAY/VAL		    49
015.DELAY/TIME		   107
016.IS/A		    49
016.IS/B		    32
017.SUB/A	 	     1
017.SUB/B		     0
018.ADD/A		     0
018.ADD/B		 22536 (gets sent to voice level)
019.DELAY/VAL		    49
019.DELAY/TIME		   225
020.IS/A		    49
020.IS/B		    32
021.SUB/A		     1
021.SUB/B		     0
022.ADD/A		     0
022.ADD/B		 23648
023.DELAY/VAL		    49
023.DELAY/TIME		   133
024.IS/A		    49
024.IS/B		    58
025.SUB/A		     0
025.SUB/B		     0
026.ADD/A		     1
026.ADD/B		 26200
027.DELAY/VAL		    49
027.DELAY/TIME		   161
028.IS/A		    49
028.IS/B		    44
029.SUB/A		     1
029.SUB/B		     0
030.ADD/A		     0
030.ADD/B		 25616
031.LIST2/INDEX		     0
031.LIST2/I0		 17152 (391.99525 Hz)
031.LIST2/I1		 17408 (415.30470 Hz)
008.sawHz	     391.99525
009.sawTune	       1.00000
010.sawLevSlew	      29.04686
011.sawLevel	     -inf
012.sqrHz	     233.08154
013.sqrTune	       1.00000
014.sqrLevSlew	      30.03124
015.sqrLevel	     -inf
016.sinHz	     155.56353
017.sinTune	       1.00000
018.sinLevSlew	      39.94542
019.sinLevel	     -12.03523
020.triHz	     195.99770
012.triTune	       1.00000
022.triLevSlew	      30.51565
023.triLevel	     -inf</code></pre>

## echo_voices keyboard and auto

### Overview
- Bees op network for midi keyboard, and/or generative


### Video
[monome aleph echo_voices preview (no talking) (aleph/dsp)](https://youtu.be/QCc0jmrdBHM)

### Flow
<pre><code>triOsc1 -> out[0] triOsc2 -> out[1] AND triOsc1 + triOsc2 (mix) -> delay line -> SVF(LP) -> out[2] and out[3] </code></pre>

### DSP module
<pre><code>echo_voices</code></pre>

### Operators
default set not included

<pre><code>012.MIDINOTE
013.MUL
014.MUL
015.ADD
016.Y
017.ADD
018.Y
019.DELAY
020.RAND
021.LIST8
022.METRO
023.TOG
024.Y
025.LL
026.FADE
027.Y
028.Y
029.ADD
</code></pre>

### Outputs
only outputs assigned/related to the patch are shown

<pre><code>012.MIDINOTE/NOTE	-> 013.MUL/A
012.MIDINOTE/VEL	-> 014.MUL/A
013.MUL/VAL		-> 015.ADD/A
014.MUL/VAL		-> 018.Y/X
015.ADD/SUM		-> 016.Y/X
016.Y/A			-> 010.triHz0
016.Y/B			-> 017.ADD/A
017.ADD/SUM		-> 014.triHz1
018.Y/A			-> 013.triLevel0
018.Y/B			-> 019.DELAY/VAL
019.DELAY/VAL		-> 017.triLevel1
020.RAND/VAL		-> LIST8/IND
021.LIST8/VAL		-> 028.Y/X
022.METRO/TICK		-> 023.TOG/BANG
023.TOG/VAL		-> 024.Y/X
024.Y/A			-> 020.RAND/TRIG
024.Y/B			-> 025.LL/IN
025.LL/VAL		-> 026.FADE/X
026.FADE/VAL		-> 029.ADD/A
027.Y/A			-> 013.triLevel0
027.Y/B			-> 017.triLevel1
028.Y/A			-> 010.triHz0
028.Y/B			-> 017.ADD/A
029.ADD/SUM		-> 027.Y/X </code></pre>

### Inputs
only ins assigned/related to patch shown

<pre><code>012.MIDINOTE/CHAN		-1 (might have to adjust initially, but should work on -1 after device recognized)
013.MUL/A			24
013.MUL/B		       256
013.MUL/TRIG			 0
014.MUL/A			 0
014.MUL/B		     30199
014.MUL/TRIG			 0
015.ADD/A		      6144
015.ADD/B		     12800
015.ADD/TRIG			 0
016.Y/X			         0
017.ADD/A		     14080
017.ADD/B		      1792 (2 whole-steps/4 semitones up)
017.ADD/TRIG			 0
018.Y/X				 0
019.DELAY/VAL			 0
019.DELAY/TIME			 1
019.DELAY/CLEAR			 0
020.RAND/MIN			 0
020.RAND/MAX			 8
020.RAND/TRIG			 0
020.RAND/SEED			 0 (I get better results sometimes with zero setting...)
021.LIST8/INDEX			 0
021.LIST8/I0		     14080 (table for note values. can use BIGNUM with 015.ADD to get values!)
021.LIST8/I1		     14592
021.LIST8/I2		     15104
021.LIST8/I3		     15872
021.LIST8/I4		     17152
021.LIST8/I5		     17664
021.LIST8/I6		     18176
021.LIST8/I7		     18944
022.METRO/ENABLE	         0 (I leave off by default for quicker/easier start-up)
022.METRO/PERIOD	      1629
022.METRO/VAL			 1
023.TOG/BANG			 0
023.TOG/MUL			 1
024.Y/X				 0
025.LL/IN			 0 (To easily transpose value range for FADE, works great!)
025.LL/IMIN			 0
025.LL/IMAX			 1
025.LL/OMIN			 0
025.LL/OMAX		       128
026.FADE/A		         0
026.FADE/B		     32767 (maxed, but only get -66 on levels, so needed another ADD...)
026.FADE/X			 0
027.Y/X				 0
028.Y/X				 0
029.ADD/A			 0
029.ADD/B		     28255 (need to add this to FADE output. levels around -8 after this increase)
029.ADD/TRIG			 0
000.timescale		   1.00000
001.fade	         149.62510 (I dont think this does anything because only one delay line)
010.triHz0		 195.99770
011.triTune0		   1.00000
012.triLevSlew0		  34.62705
013.triLevel0		  -8.27791
014.triHz1		 293.66462
015.triTune1		   1.00000
016.triLevSlew1		  34.18755
017.triLevel1		  -8.27791
018.myFiltSlew		   0.06251
019.myFQSlew		   0.06251
020.myFilt		2249.71442 (cutoff for SVF LP)
021.myFQ		   0.99999 (res for filt. on 'no res'. gets VERY loud VERY fast)
022.pos_read		   0.00000 (start of delay line parameters)
023.pos_write		   0.00000 
024.run_read		   0.00000 (I set off to enable quicker/easier start-up)
025.run_write		   0.00000 (also set off for same reason as run_read)
026.loop	       32767.00000 (I think this is max)
027.rMul		   1.00000 (default setting. setting up will increase buffer read speed(?) pitch goes up)
028.rDiv		   2.00000 (slows down buffer read(?) pitch goes down)
029.pre			-inf
030.write		  -0.05872
031.delay		 368.00000</code></pre>


## Akai minikey velocity and pitch

### Overview
* allows midi values from akai mini key to used to control table_voice pitch (sinHz) and Levels... mostly like a real keyboard
* additional ops to handle odd issue where velocity remains at max (127) even after key release

### Video
[monome aleph table_voice & formatting wavetable samples for aleph with SuperCollider (aleph/dsp)](https://youtu.be/iB7hPqP4oIE)


### DSP module
<pre><code>table_voice</code></pre>

### Operators
default set not included

<pre><code>012.MIDINOTE
013.Y
014.MUL
015.IS
016.LIST2
017.MUL
</code></pre>

### Outputs
only outputs assigned/related to the patch are shown

<pre><code>012.MIDINOTE/NOTE -> 017.MUL/A
012.MIDINOTE/VEL  -> 013.Y/X
013.Y/A           -> 014.MUL/A
013.Y/B           -> 015.IS/A
014.MUL/VAL       -> 016.LIST2/I1
015.IS/LT         -> 016.LIST2/IND
016.LIST2/VAL     -> 011.sinLevel (velocity maps to volume)
017.MUL/VAL       -> 008.sinHz (note maps to Hz/pitch)</code></pre>

### Inputs
only ins assigned/related to patch shown

<pre><code>012.MIDINOTE/CHAN     0 (could be -1 for all channels, too)
013.Y/X               0
014.MUL/A           127
014.MUL/B           256 (See Aleph Tutorial #3)
014.MUL/TRIG          0
015.IS/A            127
015.IS/B            127 (velocity remains at 127 even after key release)
015.IS/TRIG           0
015.IS/EDGE           1
016.LIST2/INDEX       0
016.LIST2/I1          0
016.LIST2/I2      32766
017.MUL/A            79
017.MUL/B           256 (See Aleph Tutorial #3)
017.MUL/TRIG          0
008.sinHz     812.44561
009.sinTune     1.00000
010.sinLevSlew  0.17185 (acts kind of like decay)
011.sinLevel       -inf (because velocity remains at 127 even after key release)</code></pre>








