The FL studio plugin SDK documentation reveals a way to specify various icons to be displayed next to a hint message. Icons must be specified in the beginning of the hint message, with each `^` paired with a lowercase letter. Multiple icons may be used, but they must all be written in the start of the message:

```python
import ui
ui.setHintMsg("^c^cHello, World!")
```

 Here is a list of icons that correspond to the codes "^a" to "^z":

| Icon            | Description | Prefix code |
| --------------- | ----------- | ----------- |
| [[icons/b.png]] | record | `^b` |
| [[icons/c.png]] | happy | `^c` |
| [[icons/d.png]] | mouse2 | `^d` |
| [[icons/e.png]] | sad | `^e` |
| [[icons/f.png]] | triangle_left_orange | `^f` |
| [[icons/g.png]] | ffwd | `^g` |
| [[icons/h.png]] | warning | `^h` |
| [[icons/i.png]] | clock | `^i` |
| [[icons/j.png]] | rewind | `^j` |
| [[icons/k.png]] | link | `^k` |
| [[icons/l.png]] | midi | `^l` |
| [[icons/m.png]] | f1 | `^m` |
| [[icons/n.png]] | imageline | `^n` |
| [[icons/r.png]] | plugin | `^r` |
| [[icons/s.png]] | files | `^s` |
| [[icons/t.png]] | eye | `^t` |
| [[icons/u.png]] | drum_pedal | `^u` |
| [[icons/v.png]] | triangle_left | `^v` |
| [[icons/w.png]] | triangle_left | `^w` |
| [[icons/x.png]] | pencil | `^x` |
| [[icons/y.png]] | knife | `^y` |
| [[icons/z.png]] | brush | `^z` |
