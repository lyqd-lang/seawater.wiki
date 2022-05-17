Variables follow a similar structure to C:<br/>
```
num a;
num b = 1;
```
clyqd comes with a few pre-defined types, the rest are in the standard library:<br/>
```
num a; // 64bit float or 32bit int
int a; // 64bit int
chr a; // Character, can hold a byte of data
str a; // String, simply an array of characters
arr:type a; // [Not implemented] Array holding `type`. If no type is provided, it'll simply guess based on first value.
```
Variables can be reassigned like so:
```
num a = 12;
a = a + 1;
// a is now 13
```
Uninitialized variables will not throw an error unless you try to use them.
```
num a;
add(a, 12); // Compiler error
a = 1;
add(a, 12); // Now we all good
```
<br/><br/>Return to [home](https://github.com/lyqd-lang/seawater/wiki)