# `Syntax: Willow` 

### [ ! ] `Data-types`

* [!] i32 - i64
* [!] i8 - i8*
* [!] ls

### [ | ] `Main-import`

```dart
@define <willow>
```

### [ | ] `Main-func`

```dart
func main() ? <- i32 {

}
```

### [ | ] `Print`

```dart
@define <willow>

func main() ? <- i32 {
     printfl:("Hello Github")?;
}
```

### [ | ] `Input`

```dart
@define <willow>

func main() ? <- i32 {
     inputfl:("Github user: ")?;
}
```

### [ | ] `Vars`

```dart
@define <willow>

func main() ? <- i32 {
     i32: x = 10?;
     @ret x?;
}
```

### [ | ] `if, else if, else`

```dart
@define <willow>

func main() ? <- i32 {
     i32: x = 10?;
     if (x == 11) ? <- i8* {
        printfl:("YAY")?;
     }else ? <- i8* {
        printfl:("NAY")?;
     }
}
```

### [ | ] `while`

```dart
@define <willow>

func main() ? <- i32 {
     while (*true) ? <- i8* {
           printfl:("Hello world")?;
     }
}
```

### [ | ] `for`

```dart
@define <willow>

func main() ? <- i32 {
     for (i32: x = 0; x < 10; x++) ? <- i8* ? <- i32 {
         printfl:("Loop: %v\n", x)?;
     }
}
```

### [ | ] `functions`

```dart
@define <willow>

func print(i8*: x) ? <- i8* {
     mut* x; -- you have to make it mut before you can print it
     printfl:("%v\n", x)?;
}

func main() ? <- i32 {
     -- call func
     print("Hello world")?;
}
```

### [ | ] `returning-functions`

```dart
@define <willow>

func input(i8*: x) ? <- i8* ? -> i8* {
     mut* x;
     @ret inputfl("%v\n", x)?;
}

func main() ? <- i32 {
     -- call func
     print("Hello world")?;
}
```