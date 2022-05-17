Functions in clyqd are declared using the `fn` keyword.<br/>
The basic syntax looks like so:<br/>
```
fn main() {
    ...
}
```
To add a return type, you can use an ->:<br/>
```
fn some_func() -> num {
    ...
}
```
Finally, you can add parameters like in most other languages:<br/>
```
fn add(num a, num b) -> num {
    ...
}
```
<br/>
You might've noticed that in the examples, there's a use of the `extern` keyword.<br/>
This keyword tells the compiler that the function in question is defined in another file which must be linked with the lyqd code. The extern keyword works in the same way as normal function declerations:
```
extern do_something();
extern do_something_but_with_params(num a);
extern do_something_but_with_params_and_a_return_type(num a, num b) -> num;
```
<br/><br/>Return to [home](https://github.com/lyqd-lang/seawater/wiki)