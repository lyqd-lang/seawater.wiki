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