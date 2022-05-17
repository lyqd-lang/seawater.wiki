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