Welcome to the flatmate wiki!

# Installation
* Copy `flatmate/` under  `Program Files (x86)/Image-Line/Shared/Python/Lib`
* Copy `FLatmateExamples/` under `[FL Userdata folder]/FL Studio/Settings/Hardware/`

If you know your way around Git, you can simply deploy some symbolic links from a local clone of FLatmate repository.

# Modules

* control - handle CC controls as named objects
* event - wrappers for accessing RECEvent controls (mixer, plugin parameters etc.)
* [flags](https://github.com/praashie/flatmate/wiki/Module:-flags) - see which **PME/TLC/HW_Dirty/UF/GT** flags are present
* hooker - extend your script with other scripts and snippets by chaining function calls together
* midi - helper functions for sending MIDI messages
* mixer - helpers for controlling mixer tracks
* snippets - small, reusable modules to be attached with **hooker**

# Tutorial

## Setting up Hooker in your script

### Option 1: module-level functions

**If you are new to programming or Python, this is recommended.**

Start your script file with the following line:

```python
from flatmate.hooker import *
```

After this, your script's namespace will contain the `Hooker` object and a set of entry functions that FL will call (`OnMidiMsg`, `OnRefresh`, ...).

#### Defining entry functions

```python
@Hooker
def OnMidiMsg(event):
    print("Installed under Hooker.OnMidiMsg based on the function name")
    
@Hooker.OnMidiIn.attach
def someOtherFunction(event):
    print("Installed under Hooker.OnMidiIn")
```

### Option 2: objects or modules

If you're familiar with Python and your script needs to handle many kinds of internal states, it's easier to define a class with a single instance instead of spamming `global` in every function. The example scripts provided by Image-line also do this, but there's some ugly boilerplate code:

```python
...
MackieCU = TMackieCU()

def OnInit():
        MackieCU.OnInit()

def OnDeInit():
        MackieCU.OnDeInit()
...
```

This is one of the reasons why `Hooker` was written:

```python
from flatmate.hooker import *
...
MackieCU = TMackieCU()
Hooker.include(MackieCU)
```

Given an object or a module, `Hooker.include` will automatically detect and install any attributes that are named like the FL entry functions.

### Option 3: functions without decorators

This is an easy way to adapt an existing script if you don't like to write `@Hooker` everywhere, and you don't like to construct an object to handle your MIDI script:

```python
from flatmate.hooker import Hooker

# Write your script normally
def OnMidiMsg(event):
    pass

# This will wrap all existing functions inside Hooker.
# Any entry functions defined after this will bypass Hooker altogether.
Hooker.install(globals())
```

## Including snippets

The `snippets` module contains useful functionality that is easy to include. 

Here's **FLatmateExamples/device_snippets.py**:

```python
# name=FLatmate snippets example
# url=https://forum.image-line.com/viewtopic.php?f=1994&t=227405

from flatmate.hooker import *
from flatmate import snippets

# Use Hooker.include() for snippets with specific behavior
Hooker.include(snippets.refreshDumper)
Hooker.include(snippets.sustainFix)

# Hooker.EntryPoint.attach() is used to attach a function to a specific entry point.
Hooker.OnNoteOn.attach(snippets.EventDumper("Note On"))
```

Example output:

```
OnRefresh(HW_Dirty_LEDs | HW_Dirty_Mixer_Controls | HW_Dirty_Mixer_Display | HW_Dirty_Mixer_Sel)
Note on: flmidimsg(
controlNum=71, 
    controlVal=64, 
    data1=71, 
    data2=64, 
    handled=False, 
    inEv=0, 
    isIncrement=0, 
    midiChan=0, 
    midiChanEx=10944, 
    midiId=144, 
    note=71, 
    outEv=0, 
    pitchBend=1, 
    pmeFlags=47, 
    port=0, 
    pressure=71, 
    progNum=71, 
    res=0, 
    senderId=64, 
    status=144, 
    sysex=None, 
    timestamp=0, 
    velocity=64)
pmeFlags: PME_FromMIDI | PME_LiveInput | PME_PreviewNote | PME_System | PME_System_Safe
```