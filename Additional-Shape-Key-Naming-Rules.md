## Shape Key Naming Scheme
This tool functions and makes decisions based on the data extrapolated from shape keys. The way the add-on determines what type of expression the shape key should be is based on the shape keys name. In order to make the tool as fast as possible for importing I developed a system to categorize mesh names based the expression names included in the vanilla game.

### Eye Shapes
Eye shape keys must contain at least one the terms from the following list:

`eye, blink, harf, half`
<br>
<br>
### Mouth Shapes
Mouth Shape Keys are slightly more complicated. First off, they must not contain any word from the eye list, and they must then contain at least one of the terms in this list:

`mouth, face, ouch, down, talk, heavyattack, voice, pattern, escape, attack, heavyouch, ottotto, fura, hot, bound, result`
<br>
<br>
### Skipped Shapes
Shape keys that do not contain any of the terms in the two above lists will be skipped and no mesh will be generated
<br>
<br>
## Reasoning
This distinction is made because some expressions in smash contain both these terms, an example being: `trail_Blink_Heavyhit_VIS_O_OBJShape` for the eye mesh, and `trail_Mouth_Heavyhit_VIS_O_OBJShape` for the mouth mesh. In both these cases, the term heavyhit is found; to make the tool handle most (if not all) edge cases eye is given priority for this overlap. 

Refer to the following chart regarding shape key name to expression type determination:
| Shapekey name                       | Found Word(s)   | Expression Type Decision |
|-------------------------------------|-----------------|--------------------------|
| trail_Blink_Heavyhit_VIS_O_OBJShape | blink, heavyhit | Eye                      |
| trail_Mouth_Heavyhit_VIS_O_OBJShape | mouth, heavyhit | Mouth                    |
| Expression 1 (Eye)                  | eye             | eye                      |
| Expression 2 (Mouth)                | mouth           | mouth                    |
| Expression 3 (Eye + Mouth)          | eye, mouth      | eye                      |
| Basis                               | NONE            | SKIP                     |

## EASY MODE
If you are still unclear on how this system works, it would be best to name your expression in a simple way such as: 

`Openblink (Eyes)` *and* `Face_N (Mouth)`

This way is fool proof but will require some additional renaming prior to export.
