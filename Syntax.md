### Picture Elements

_Every element you can design your image with and their accepted standard variables_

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

### Standard Variables

_Values to change the appearance of a picture element_

<br>

`pos=(x, y)`

`size=(width, height)` _for generated elements (Text, Boxes, etc.)_

`resize=(width, height)` _for existing elements (Emojis, Images, etc.)_

`color=(r, g, b)` _for single rgb-color_

`color=LinearGradientColor((r1, g1, b1),(r2, g2, b2),gradient-orientation)` _for gradient_
> _**gradient-orientation:**_ 1 = left to right / 0 = top to bottom

`radius=(value)`

`line_width=(value)`
> _**value:**_ -1 = color will fill element / > 0 = no fill and stroke with corresponding width

`url='image-url'`

`emoji='emoji'`

`align_x='align'`
> _**align:**_ center, right, left

`align_y='align'`
> _**align:**_ center, top, bottom

`max_size=(width, height)` _bounding box of text element_

`font_size=integer`

`text='string'`

`font='font-weight'`
> _**font-weight:**_ regular, bold, italic, etc.

`direction='orientation'`
> _**orientation:**_ x = horizontal / y = vertical

`percentage=float`
> _**float:**_ value between 0 (0%) and 1 (100%)

<br>

***

<br>

### Custom Variables

_Additionally you can create custom variables to use data from external sources inside your image. Every value of a [standard variable](https://github.com/skillor/imagestack-python/wiki/Syntax#standard-variables) can be replaced by a [custom variable](https://github.com/skillor/imagestack-python/wiki/Syntax#custom-variables) of the correct data type (string=string, int=int, etc.). The new custom variable can then be used in python outside of the Imagestack syntax._

<br>

`Variable('variable-name')`
> create custom variable

`Variable('variable-name').formatted('your text {} your text')`
> format variable content

`EqualityVariable(Variable('variable-name'), 'compare_value', 'if_equal', 'if_unequal')`
> if condition with custom variable

`EqualityVariable(Variable('variable-name'), 'compare_value', 'if_equals', 'if_greater', 'if_smaller')`
> comparison with smaller and greater

<br>

**Example**

    rank = 24

```python
TextLayer(
        text=Variable('rank'),
        )
```
> Text will say

    24

**You can also format the imported data**

```python
TextLayer(
        text=Variable('rank').formatted('#{}'),
        )
```

> Text will say

    #24

```python
TextLayer(
        text=Variable('rank').formatted('{:.2f}x'),
        )
```

> Text will say

    24.00x

**Or use an if condition to show the text**

```python
TextLayer(
        text=EqualityVariable(Variable('rank'), 0, '', Variable('rank')),
        )
```

> Text will not show when rank=0

<br>

***

<br>

### Full Example

_Get an insight on how a complete image is designed_

**Result**

![image](https://user-images.githubusercontent.com/83352171/159276068-bd7b2abd-c3db-45ad-9754-89142128a9a9.png)

**Code**

```python
ImageStack([
    RectangleLayer(
        pos=(0, 0),
        line_width=-1,
        size=(600, 150),
        radius=20,
        color=(48, 50, 55),
    ),

    WebImageLayer(
        pos=(15, 15),
        resize=(120, 120),
        url='https://bot.to/wp-content/uploads/2020/09/public-bump_5f722c0ee51a4.png'
    ),

    RectangleLayer(
        pos=(15, 15),
        size=(120, 120),
        color=(48, 50, 55),
        radius=-60,
    ),

    # Emoji
    EmojiLayer(
        pos=(147, 15),
        resize=(40, 40),
        emoji='🔥'
    ),

    # Progressbar BG
    ProgressLayer(
        pos=(150, 115),
        percentage=1,
        line_width=-1,
        direction='x',
        size=(430, 20),
        radius=10,
        color=(87, 87, 87)
    ),

    # Progressbar
    ProgressLayer(
        pos=(150, 115),
        percentage=0.5,
        line_width=-1,
        direction='x',
        size=(430, 20),
        radius=10,
        color=LinearGradientColor((241, 110, 24),
                                  (255, 222, 7),
                                  1)
    ),

    # Username
    TextLayer(
        pos=(200, 39),
        align_y='center',
        font='regular',
        font_size=35,
        text='Username',
        color=Variable('color'),
        max_size=(280, 35)
    ),

    # Lvl.
    TextLayer(
        pos=(150, 92),
        font='regular',
        font_size=22,
        text='Lvl.',
        color=(103, 103, 103),
        max_size=(30, 22)
    ),

    # Lvl-value
    TextLayer(
        pos=(188, 87),
        font='regular',
        font_size=28,
        text=Variable('lvl'),
        color=(255, 255, 255),
        max_size=(100, 28)
    ),

    # Rank
    TextLayer(
        pos=(578, 24),
        align_x='right',
        font='bold',
        font_size=35,
        text=Variable('rank').formatted('#{}'),
        color=Variable('color'),
        max_size=(90, 30)
    ),

    # Xp Multiplier
    TextLayer(
        pos=(580, 72),
        align_x='right',
        font='regular',
        font_size=20,
        text=EqualityVariable('xp_multiplier', 1, '', Variable('xp_multiplier').formatted('{:.2f}x')),
        color=EqualityVariable('xp_multiplier', 1, (0, 0, 0), (47, 172, 102),
                               EqualityVariable('xp_multiplier', 0, (255, 128, 0), (255, 128, 0), (220, 20, 60))),
        max_size=(150, 20),
    ),

    TextLayer(
        pos=(580, 95),
        align_x='right',
        font='regular',
        font_size=18,
        text=FormattedVariables(['xp', 'max_xp'], '{} / {} XP'),
        color=(170, 170, 170),
        max_size=(280, 18)
    )
])
```
