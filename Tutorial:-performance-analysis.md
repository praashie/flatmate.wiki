When your script needs to deal with lots of events, FL studio might begin to stutter or freeze altogether. This could be caused by:
* `OnDirtyMixerTrack` being spammed by FL
  * Complain in the forums, or use `OnIdle` instead
* Sending excessive amounts of MIDI data, such as controller feedback or LCD text
  * Enable throttling from the FLatmate wrappers
* Excessive debug printing. **Printing to FL's Script Output window is very slow**.

`Hooker` provides an easy way to analyze how much time is spent on each script event call:
```python
>>> Hooker.startProfiling()
```
You can now try stressing your script by tweaking lots of hardware and software controls. At any time, you can print results with `Hooker.printProfiling()`:

```
OnInit               : max:   0.0 ns, mean:   0.0 ns, variance:   0.0 ns, total:   0.0 ns
OnDeInit             : max:   0.0 ns, mean:   0.0 ns, variance:   0.0 ns, total:   0.0 ns
OnIdle               : max: 806.3 μs, mean: 221.1 μs, variance:   5.4 ns, total: 184.2 ms
OnRefresh            : max: 233.9 μs, mean:  11.4 μs, variance: 523.3 ns, total:   5.6 ms
OnDoFullRefresh      : max:   0.0 ns, mean:   0.0 ns, variance:   0.0 ns, total:   0.0 ns
OnUpdateBeatIndicator: max:   0.0 ns, mean:   0.0 ns, variance:   0.0 ns, total:   0.0 ns
OnDisplayZone        : max:   0.0 ns, mean:   0.0 ns, variance:   0.0 ns, total:   0.0 ns
OnUpdateLiveMode     : max:   0.0 ns, mean:   0.0 ns, variance:   0.0 ns, total:   0.0 ns
OnDirtyMixerTrack    : max:   0.0 ns, mean:   0.0 ns, variance:   0.0 ns, total:   0.0 ns
OnUpdateMeters       : max:   0.0 ns, mean:   0.0 ns, variance:   0.0 ns, total:   0.0 ns
OnWaitingForInput    : max:   0.0 ns, mean:   0.0 ns, variance:   0.0 ns, total:   0.0 ns
OnSendTempMsg        : max:   0.0 ns, mean:   0.0 ns, variance:   0.0 ns, total:   0.0 ns
OnMidiIn             : max: 221.7 μs, mean:   3.0 μs, variance:  29.1 ns, total:  31.6 ms
OnMidiMsg            : max: 714.5 μs, mean:   1.9 μs, variance:  57.9 ns, total:  20.0 ms
OnMidiOutMsg         : max:   0.0 ns, mean:   0.0 ns, variance:   0.0 ns, total:   0.0 ns
OnNoteOn             : max:   0.0 ns, mean:   0.0 ns, variance:   0.0 ns, total:   0.0 ns
OnNoteOff            : max:   0.0 ns, mean:   0.0 ns, variance:   0.0 ns, total:   0.0 ns
OnControlChange      : max:   5.6 ms, mean: 528.4 μs, variance: 175.5 ns, total:   5.5 s
OnProgramChange      : max:   0.0 ns, mean:   0.0 ns, variance:   0.0 ns, total:   0.0 ns
OnPitchBend          : max:   0.0 ns, mean:   0.0 ns, variance:   0.0 ns, total:   0.0 ns
OnKeyPressure        : max:   0.0 ns, mean:   0.0 ns, variance:   0.0 ns, total:   0.0 ns
OnChannelPressure    : max:   0.0 ns, mean:   0.0 ns, variance:   0.0 ns, total:   0.0 ns
```