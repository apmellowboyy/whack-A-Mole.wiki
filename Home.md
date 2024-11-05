Welcome to the whack-A-Mole wiki!
[pygameZero (2).zip](https://github.com/user-attachments/files/17563506/pygameZero.2.zip)

``` python
def on_mouse_down(pos):
    global score
    if mole.collidepoint(pos):
        score += 1
        mole.visible = False
```