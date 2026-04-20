### Welcome to the willow wiki!

Here is some syntax

```c
@define <willow>

func main() ? <- i32 {
     i8*: user = inputfl:("Enter your name: ")?;
     if (user == "Ghost") ? <- i8* {
         printfl:("Hello Ghost!")?;
     }else ? <- i8* {
         printfl:("Hello %v", user)?;
     }
}
```