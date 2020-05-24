When debugging, `flags` shows you which binary flags make up a given integer.
The module contains the following `FlagParser`s:
* `PME`
* `TLC`
* `HW_Dirty`
* `UF`
* `GT`

Integers can be parsed into flag strings by calling a `FlagParser`:
```python
>>> from flatmate import flags
>>> print(flags.PME(55))
PME_FromHost | PME_FromMIDI | PME_LiveInput | PME_System | PME_System_Safe
```

Each `FlagParser` also provides "convenient" access to each of the flags:
```python
>>> flags.PME.System_Safe
4
```

See also: `snippets.refreshDumper`