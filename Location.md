# Location API
`_G.Location`

## Functions
### Location.new ( `str` world | `dbl` x | `dbl` y | `dbl` z ) <br> Location.new ( `str` world | `dbl` x | `dbl` y | `dbl` z | `flt` yaw | `flt` pitch )

> *world* can be `nil` <br>
> *yaw* and *pitch* default to `0` <br>
> ***returns** `loc` : a new Location*

### Location.clone ( `loc` loc )

> ***returns** `loc` : a copy of the passed location*

### Location.distance ( `loc` a | `loc` b )

> ***returns** `dbl` : the distance between two locations

### Location.sqrDistance ( `loc` a | `loc` b )

> ***returns** `dbl` : the squared distance between two location

### Location.toHighest ( `loc` loc )

> ***returns** `loc` : a new location with its `y` coordinate at the highest block location* <br>
> *note: requires world not be `nil`*

### Location.toString ( `loc` loc )

> ***returns** `str` : the location converted to a string*

### Location.add ( `loc` a | `loc` b )

> ***returns** `loc` : a new location resulting from adding `b` to `a`*

### Location.add ( `loc` loc | `dbl` x | `dbl` y | `dbl` z )

> ***returns** `loc` : a new location by adding `x`, `y`, and `z` to the respective coordinates of `a`*

### Location.subtract ( `loc` a | `loc` b )

> ***returns** `loc` : a new location resulting from subtracting `b` from `a`*

### Location.subtract ( `loc` loc | `dbl` x | `dbl` y | `dbl` z )

> ***returns** `loc` : a new location by subtracting `x`, `y`, and `z` from the respective coordinates of `a`*

### Location.multiply ( `loc` loc | `dbl` s )

> ***returns** `loc` : a new location by multiplying each coordinate of `loc` by a scalar `s`*

### Location.divide ( `loc` loc | `dbl` s )

> ***returns** `loc` : a new location by dividing each coordinate of `loc` by a scalar `s`*

### Location.negate ( `loc` loc )

> ***returns** `loc` : a new location by dividing multiplying coordinate of `loc` by `-1`*

### Location.zero ( `loc` loc )

> ***returns** `loc` : a new location by setting each coordinate of `loc` to `0`* <br>
> *note: this maintains `world`*

# Location Userdata
Each location object acts as a *pointer* to a Bukkit Location. <br>
> [!CAUTION]
> Member functions of the location userdata will not return a new userdata, they are performed on the underlying Bukkit Location. <br>
> (This remains true except for the `toHighest` function. It will **always** return a new location userdata.)

> [!TIP]
> The arithmetic operations: `+`, `-`, `*`, & `/` all work between location userdata. <br>
> The unary operation: `-` & `#` work on location userdata. 
> - `-` will flip the signs of the `x`, `y`, & `z` coordinates.
> - `#` will return the magnitude *(length)* of the `x`, `y`, & `z` coordinates.
> 
> When operations are used, a new location userdata is returned.

## Values
| Index    | Type          | Get | Set |
|--------: | :-----------: | --- | --- |
| `world`  | `str` / `nil` | Yes | Yes |
| `x`      | `dbl`         | Yes | Yes |
| `y`      | `dbl`         | Yes | Yes |
| `z`      | `dbl`         | Yes | Yes |
| `yaw`    | `flt`         | Yes | Yes |
| `pitch`  | `flt`         | Yes | Yes |
| `blockX` | `int`         | Yes | **No**  |
| `blockY` | `int`         | Yes | **No**  |
| `blockZ` | `int`         | Yes | **No**  |

## Functions
### location:add ( `loc` loc)
### location:add ( `dbl` x | `dbl` y | `dbl` z)
### location:subtract ( `dbl` x | `dbl` y | `dbl` z)
### location:multiply ( `dbl` s )
### location:divide ( `dbl` s )
### location:negate ( )
### location:zero ( )
### location:toString ( )
### location:distance ( `loc` loc )
### location:sqrDistance ( `loc` loc )
### location:clone ( )
### location:toHighest ( )