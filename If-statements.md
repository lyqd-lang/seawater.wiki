If statements follow a structure similar to C, except it doesn't require the condition to be wrapped in `()`:<br/>
```
if a == b {
    ...
}
```
Due to the way SeaWater parses if statements, this is fully valid syntax too:<br/>
```
if a == b
    ...
```
Although it only allows for one statements, the former allows for multiple statements.<br/>
The contidion of an if statement isn't limited to comparisons, so you can do stuff like:
```
if a { ... }
if a + b { ... }
if a / 10 * 63 - 100 * 4 / 2 { ... }
```
Because of all the factors mentioned above, you can define an if statement like so:
```
if a b;
```
where the condition is `a` and the body is `b`.<br/>
As any other language, clyqd also has else/elseif which can be done like so:<br/>
```
if a {
    ...
} else if b {
    ...
} else if c {
    ...
} else if d {
    ...
} else {
    ...
}
```
<br/><br/>Return to [home](https://github.com/lyqd-lang/seawater/wiki)