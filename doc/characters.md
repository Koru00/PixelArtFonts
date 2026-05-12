# Characters

This are the defult characters that the Sprite to Font tools will look for, if it doesn't find some of this it will put a defult style for the mising one.
A font can also implement non standard characters, like Hiragana, but it need to specify it in the tool.

## Supported characters
    In aphabetic order:

### Symbols

- !
- "
- #
- $
- %
- &
- '
- (
- )
- *
- ,
- -
- .
- /
- :
- ;
- <
- =
- >
- ?
- @
- [
- \
- ]
- ^
- _
- `
- {
- |
- }
- ~
- °

### Numbers

- 0
- 1
- 2
- 3
- 4
- 5
- 6
- 7
- 8
- 9

### Letters

Capital letters:

- A
- B
- C
- D
- E
- F
- G
- H
- I
- J
- K
- L
- M
- N
- O
- P
- Q
- R
- S
- T
- U
- V
- W
- X
- Y
- Z

Lowercase:

- a
- b
- c
- d
- e
- f
- g
- h
- i
- j
- k
- l
- m
- n
- o
- p
- q
- r
- s
- t
- u
- v
- w
- x
- y
- z

- à
- è
- é
- ì
- ò
- ù

## Standard characters dimension

- H1 (Title 1):
    Height: 24 px.
    Width: 14 to 16 px.
- H2 (Title 2):
    Height: 22 px.
    Width: 13 to 15 px.
- H3 (Title 3):
    Height: 20 px.
    Width: 12 to 14 px.
- H4 (Title 4):
    Height: 18 px.
    Width: 11 to 13 px.
- P (Paragraph):
    Height: 16 px.
    Width: 10 to 12 px.
- B (Bolder):
    Same as Paragraph.
- I (Italic):
    Same as Paragraph.

Fonts can implement custom dimensions in the `CUSTOM` file.

Usualy a font contain only on type of style of characters, like only paragraph style.
If only one dimension is specified like (16x10 px) if the software need a bigger or smaller characters size it will downscale or upscale it, but becouse they aren't vector image the result could look not so good.
