## Global Functions
| Name | Returns | Parameters | *Notes* |
| ---- | ---- | ---- | ---- |
| `Vector3` . new | `Vector3` | `<double>` x<br>`<double>` y<br>`<double>` z | |
| `Vector3` . random | `Vector3` | | |
| ... | ... | ... | *All functions of a Vector3 instance.*<br>i.e. `vec3:add(...)` → `Vector3.add(..., ...)` |

## Global Variables
| Name | Value |
| - | :-: |
| **`Vector3` . Up** | <`0`, `1`, `0`> |
| **`Vector3` . Down** | <`0`,`-1`, `0`> |
| **`Vector3` . Zero** | <`0`, `0`, `0`> |
| | |
## Fields
| Name | Type | *Notes* |
| ---- | ---- | ---- |
| x | `float` | *All fields are read only* |
| y | `float` | |
| z | `float` | |
| blockX | `int` | |
| blockY | `int` | |
| blockZ | `int` | |
## Functions
| Name | Returns | Parameters | *Notes* |
| ---- | ---- | ---- | ---- |
| clone | `Vector3` | | |
| length | `double` | | |
| lengthSquared | `double` | | |
| neg | `Vector3` | | |
| normalize | `Vector3` | | | 
| toString | `string` | | |
| floor | `Vector3` | | |
| ceil | `Vector3` | | |
| distance | `double` | `Vector3` | |
| distanceSquared | `double` | `Vector3` | |
| mid | `Vector3` | `Vector3` | *One new object vs. two for `(v1 + v2) / 2`* |
| cross | `Vector3` | `Vector3` | *Cross Product* |
| angle | `float` | `Vector3` | |
| dot | `double` | `Vector3` | *Dot Product* |
| add | `Vector3` | `Vector3` | |
| sub | `Vector3` | `Vector3` | |
| max | `Vector3` | `Vector3` | *Max of each: `x`, `y`, `z`* |
| min | `Vector3` | `Vector3` | *Min of each: `x`, `y`, `z`* |
| multiply | `Vector3` | `Vector3` \| `double` | *Not Matrix Multiplication*<br>*Element-wise multiplication <`x1*x2`,`y1*y2`,`z1*z2`>*|
| divide | `Vector3` | `Vector3` \| `double` | *Element-wise division<`x1/x2`,`y1/y2`,`z1/z2`>*
| equals | `boolean` | `Vector3` \| `Location` | |