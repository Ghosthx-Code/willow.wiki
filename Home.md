# `Willow: Home`

Welcome to Willows wiki. 
Here We go over the syntax, goals, etc 

# `Coding Langs`

* [ 1 ] C
* [ 2 ] Makefile
* [ 3 ] Rust
* [ 4 ] LLVM
* [ 5 ] python
* [ 6 ] toml
* [ 7 ] java

# `Syntax`

```c
@define <willow>

func main() ? <- i32 { 
     i32: x = 42?;
     @ret x?;
}

-- returns 42

```
* For more syntax go to the syntax page.

# `goals`

* [ 1 ] Making the best lang
* [ 2 ] Making the fasts lang
* [ 3 ] Making Willow have system level programming
* [ 4 ] Go back to set one and redo

# `To Install`

```bash
sudo apt update
sudo apt install gcc git

git clone https://github.com/Ghosthx-Code/willow.git
cd willow

gcc build/oak.c -o oak
mv oak /usr/local/bin/

mv willow/ .
make clean
make
```