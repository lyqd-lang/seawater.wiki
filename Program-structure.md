clyqd programs are structured like any other statically typed language, in which you declare a main entry point for your program:<br/>
```
fn main() {
    ...
}
```
Since the parser and compiler don't know (or care) whether you're in the global scope, this is technically valid syntax:<br/>
```
if a == b {
    ...
}

fn main() {
    ...
}
```
Tho it'll never run due to it being in the global scope. Some issued that arise because of this come with the way variables in clyqd work. This will not throw a compile time error, but you will either segfault or experience undefined behavior:
```
num a = 12;

fn main() {
    if a == 12 {
        ...
    }
}
```
<br/><br/>
Commants! They are the exact same as in C:
```
// This is a comment
/*
This is a multi-line comment
*/
```

<br/><br/>Return to [home](https://github.com/lyqd-lang/seawater/wiki)