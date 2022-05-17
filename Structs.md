[Not implemented in compiler]

Structs in lyqd work similar to the ones in C++. You can define a structure using this syntax:<br/>
```
struct Point {
    num x;
    num y;
}
```
Structs can have functions in them:
```
struct Vector3 {
    num x;
    num y;
    num z;
    fn add(Vector3 self, Vector3 other) {
        self.x = self.x + other.x;
        self.y = self.y + other.y;
        self.z = self.z + other.z;
    }
}
```
Notice how the function takes in a self argument. This is a reference to the instance of which this function was called. Modifying this instance will modify the actual instance of the structure, which allows for the example above to exist within clyqd.<br/>
To call a function within a struct, you simply use this syntax:
```
some_struct_instance.do_something(1, 2);
```
Due to clyqd not supporting static functions (bloat), you cannot do something like:
```
struct Vector3 {
    ...
    fn add(...) {...}
}
Vector3.add(some_vector);
```
It'll throw a compiler error.<br/>

<br/><br/>Return to [home](https://github.com/lyqd-lang/seawater/wiki)