```c
-- import willow
@define <willow>

-- more functions
func print(i8*: x) ? <- i8* {
     printfl:("%v" x)?;
}

-- main functions
func main() ? <- i32 { -- i32 is like int main() in C/C++
     printfl:("Hello world")?; -- prints
     inputfl:("Enter your name: ")?; -- inputs
     <data-type>: <name> = <value> -- making vars
     if (<name> == <value>) ? <- i8* { -- the ? <- i8* is the data-type that is being outputed
         printfl:("%v", <name>)?; -- the %v prints vars
     }else ? <- i8* {
         printfl("NO")?; 
     }
     while (*true) ? <- i8* {
          printfl:("Hello")?;
     }
     for (i32: x = 0; x < 10; x++) ? <- i32 {
         printfl:("%v", x)?;
     }
}
``