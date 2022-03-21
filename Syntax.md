### Variables

_Values to change the appearance of a picture element_

<br>

* #### Position

    `pos=(x-coordinate, y-coordinate)`

<br>

* #### Size

    `size=(width, height)` _for generated elements (Text, Boxes, etc.)_

    `resize=(width, height)` _for imported elements (Emojis, Images, etc.)_

<br>

* #### Color

    `color=(r, g, b)` for single rgb-color

    `color=LinearGradientColor((r1, g1, b1),(r2, g2, b2),gradient-orientation)` _for gradient_
    > _**gradient-orientation:**_ 1 = left to right / 0 = top to bottom

<br>

* #### Border-Radius

    `radius=(value)`

<br>

* #### Stroke & Fill

    `line_width=(value)`
    > _**value:**_ -1 = color will fill element / > 0 = no fill and stroke with corresponding width

<br>

* #### Image

    `url='image-url'`

<br>

* #### Emoji

    `emoji='emoji'`

<br>

* #### Text

    `max_size=(width, height)` _bounding box of text element_

    `font_size=integer`

    `text='string'`

    `font='font-weight'`
    > _**font-weight:**_ regular, bold, italic, etc.

<br>

* #### Progress-Bar

    `direction='orientation'`
    > _**orientation:**_ x = horizontal / y = vertical

    `percentage=float`
    > _**float:**_ value between 0 (0%) and 1 (100%) 

<br>

***

<br>

### Picture Elements

_Every element you can design your image with and their accepted variables_

<br>

* #### RectangleLayer

  > pos

  > line_width

  > size

  > radius

  > color

<br>

* #### WebImageLayer

  > pos

  > resize

  > url

<br>

* #### EmojiLayer

  > pos

  > resize

  > emoji

<br>

* #### TextLayer

  > pos

  > align_y

  > font

  > font_size

  > text

  > color

  > max_size

<br>

* #### ProgressLayer

  > pos

  > percentage

  > line_width

  > direction

  > size

  > radius

  > color

<br>

***

<br>


