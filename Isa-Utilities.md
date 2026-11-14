# Welcome to Isa Utilities Wiki
In this wiki, you will know all about the functions in Isa Utilities (or IsaU)

# How to install???
To install, just run this command in terminal (with pip):
```batch
pip install isau
```
# What is the Isau?
Isau is a module that you can program in almost any languages and, in this wiki, I will explain how to use the functions

# Functions
That is the functions:

## 1. Color Initialize
A pre-configuration to use colorama, not necessary, but you can't use this function in F5 of the python IDLE

Use: `colorinitialize()`

Requisits:

That is an example:
```python
# example
from isau import colorinitialize
from colorama import init, Fore, Style

colorinitialize()

print(f"{Fore.GREEN}Hello, in green!!!")
```

## 2. Terminal Title
A function to edit the python terminal title

Use: `terminaltitle(title)`

Requisits:

That is an example:
```python
# example
from isau import terminaltitle

terminaltitle("My Python Program 1.0")
```

## 3. SQL Sender
A sender of archive to SQL File Tables, also work to any folder & file

Use: `sqlsender(localdir, filetable)`

Requisits: A SQL, you can create [here](https://www.microsoft.com/en-us/download/details.aspx?id=108836) in SQL SERVER 2025 and manage [here direct install](https://aka.ms/ssms/22/release/vs_SSMS.exe)

That is an example:
```python
# example
from isau import sqlsender

myfile = r"C:\my\archive\file" # Is recommended that you use a variable to run the functions, but you can use straight in the function
myfiletable = r"\\DESKTOP-MYCOMPUTER\MyDataBase\ArchiveTable"

sqlsender(myfile, myfiletable)
```

## 4. SQL Connect (Encrypted)
A connecter to SQL, you can connect much more easier than the original form (ENCRYPTED) 

Use: `sqlconnectencrypted(DRIVER, SERVER, DATABASE, TRUSTED_CONNECTION, TRUSTSERVERCERTIFICATE)`

Requisits: A SQL, you can create [here](https://www.microsoft.com/en-us/download/details.aspx?id=108836) in SQL SERVER 2025 and manage [here direct install](https://aka.ms/ssms/22/release/vs_SSMS.exe) and the sqlalchemy & pandas (pre-installed running the `pip install isau`)

That is an example:
```python
# example
from isau import sqlconnectencrypted

DRIVER = "ODBC Driver 18 for SQL Server" # The driver of your SQL (You don't need to put the {}, the function already put the {})
SERVER = "localhost\\SQLEXPRESS" # The name & instance of your SQL (The name is originally the name of computer, like this --> DESKTOP-S9J20JS
DATABASE = "My Beatiful Database" # The name of your DataBase
TC = "yes" # To SQL trust the connection (yes or no)
TSC = "yes" # To Python trust the Server Certificate (yes or no)

sqlconnectencrypted(DRIVER, SERVER, DATABASE, TC, TSC)
```

## 5. SQL Connect (Unencrypted)
A connecter to SQL, you can connect much more easier than the original form (UNENCRYPTED) 

Use: `sqlconnectunencrypted(DRIVER, SERVER, DATABASE, TRUSTED_CONNECTION)`

Requisits: A SQL, you can create [here](https://www.microsoft.com/en/download/details.aspx?id=108836) in SQL SERVER 2025 and manage [here direct install](https://aka.ms/ssms/22/release/vs_SSMS.exe) and the sqlalchemy & pandas (pre-installed running the `pip install isau`)

That is an example:
```python
# example
from isau import sqlconnectunencrypted

DRIVER = "ODBC Driver 18 for SQL Server" # The driver of your SQL (You don't need to put the {}, the function already put the {})
SERVER = "localhost\\SQLEXPRESS" # The name & instance of your SQL (The name is originally the name of computer, like this --> DESKTOP-S9J20JS
DATABASE = "My Beatiful Database" # The name of your DataBase
TC = "yes" # To SQL trust the connection (yes or no)

sqlconnectunencrypted(DRIVER, SERVER, DATABASE, TC, TSC)
```

## 6. SQL Query
SQL Query is a function that makes easier make querys to SQLs (Note: USE THE SQLCONNECTENCRYPTED OR SQLCONNECTUNENCRYPTED TO RUN THIS FUNCTION)

Use: `sqlquery(QUERY)`

Requisits: A SQL, you can create [here](https://www.microsoft.com/en/download/details.aspx?id=108836) in SQL SERVER 2025 and manage [here direct install](https://aka.ms/ssms/22/release/vs_SSMS.exe) and the sqlalchemy & pandas (pre-installed running the `pip install isau`) function requisits: `sqlconnectunencrypted` or `sqlconnectencrypted`

That is an example:
```python
# example
from isau import sqlquery

query = "SELECT name, file_type, cached_file_size, creation_time FROM dbo.MyFileTable" # A query example that select some infos of a filetable

sqlquery(query)
```
SQL CODE:
```sql
SELECT name, file_type, cached_file_size, creation_time FROM dbo.MyFileTable
```

## 7. Cmd (Command 1 line)
This function makes you can run command line commands in python!!!

Use: `cmd(command)`

Requisits:

That is an example:
```python
# example
from isau import cmd

code = "echo Hello in batch!!!!!!!!!!"

cmd(code)
```
CMD CODE:
```cmd
echo Hello in batch!!!!!!!!!!
```
## 8. VBS (Visual Basic Script)
This function makes you can run vbs commands in python!!! (Just in Windows)

Use: `vbs(vbscommand)`

Requisits: Windows x64 or X86

That is an example:
```python
# example
from isau import vbs

code = """
MsgBox "Running vbs in python!!!", vbInfo, "Information" ' To run a MsgBox
"""

vbs(code)
```
VBS CODE:
```vbs
MsgBox "Running vbs in python!!!", vbInfo, "Information" ' To run a MsgBox
```
## 9. C
This function makes you can run C commands in python!!!

Use: `c(ccode)`

Requisits: MSYS2, you can download [here, direct install](https://github.com/msys2/msys2-installer/releases/download/2026-09-27/msys2-x86_64-20260927.exe) and gcc compilator in MSYS2

That is an example:
```python
# example
from isau import c

code = """
#include <stdio.h>

int main() {
    printf("Hello, in Python + C!\n");
    return 0;
}
"""
c(code)
```
C CODE:
```c
#include <stdio.h>

int main() {
    printf("Hello, in Python + C!\n");
    return 0;
}
```
## 10. C++ (cpp)
This function makes you can run C++ commands in python!!!

Use: `cpp(cppcode)`

Requists: MSYS2, you can download [here, direct install](https://github.com/msys2/msys2-installer/releases/download/2026-09-27/msys2-x86_64-20260927.exe) and g++ compilator in MSYS2

That is an example:
```python
# example
from isau import cpp

code """
#include <iostream>

int main() {
    std::cout << "Hello, in python + c++" << std::endl;
    return 0;
}
"""

cpp(code)
```
C++ CODE:
```cpp
#include <iostream>

int main() {
    std::cout << "Hello, World!" << std::endl;
    return 0;
}
```
## 11. C# (cs)
This function makes you can run C# commands in python!!!

Use `cs(cscode)`

Requisits: Dotnet, you can download [here](https://dotnet.microsoft.com/en/download)

That is an example:
```python
# example
from isau import cs

code = 'Console.WriteLine("Hello, in python + C#!!!")'

cs(code)
```
C# CODE:
```cs
Console.WriteLine("Hello, in python + C#")
```
## 12. JavaScript (Node.js)
This function makes you can run Node.js commands in python!!!

Use: `nodejs(javascriptcode)`

Requisits: Node.js, you can download [here](https://nodejs.org/en/download) (in end, put NPM, to run react codes)

That is an example:
```python
# example
from isau import nodejs

code = """
console.log("Hello, in Python + JS");
"""

nodejs(code)
```
NODE.JS CODE:
```js
console.log("Hello, in Python + JS");
```
## 13. React
This function makes you can create React projects in python!!! (Unfortunately, you can't program in this language in this function, you just can create the folder of the project in python folder)

Use: `react(appname)`

Requisits: Npm, you can download in Node.js, by using npm in end, download [here](https://nodejs.org/en/download)

That is an example:

createproject.py
```python
# example
# To name the project
from isau import react

name = "mybeautifulproject" # For safety, don't put any space or special character in project name

react(name)
```
When asking to you which compiler use, is recommended use `OxLint`

After compile, edit `App.jsx`:

App.jsx (Example)
```jsx
function App() {
  return (
    <div>
      <h1>Hello in React + Python!</h1>
    </div>
  );
}

export default App;
```
## 14. CSS (Cascading Style Sheets)
This function makes you can run CSS commands in python!!! (Integrate in HTML Code)

Use: `css(csscode)`

Requisits:

That is an example (With HTML function):
```python
# example
from isau import css, html

codecss = """
body {
    background-color: #f0f0f0;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
}

.hello {
    color: #2b6cb0;
    font-size: 3rem;
    font-family: Arial, sans-serif;
    text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
}
"""
css(codecss)

codehtml = f"""
<!DOCTYPE html>
<html lang="en-us">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hello</title>
</head>
<body>
    <h1 class=".hello">Helloooooooo</h1>
</body>
</html>
"""
html(codehtml, codecss)
```
CSS CODE
```css
body {
    background-color: #f0f0f0;
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    margin: 0;
}

.hello {
    color: #2b6cb0;
    font-size: 3rem;
    font-family: Arial, sans-serif;
    text-shadow: 2px 2px 4px rgba(0, 0, 0, 0.2);
}
```
HTML CODE:
```html
<!DOCTYPE html>
<html lang="en-us">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Hello</title>
</head>
<body>
    <h1 class=".hello">Helloooooooo</h1>
</body>
</html>
```
## 15. Html
This function makes you can run HTML commands in python!!!

Use `html(htmlcode, stylesheet)

Requisits: Function Requisits: Not mandatory, `css`, `php`

That is an example:
```python
# example
from isau import html

code = """
<!DOCTYPE html>
<html lang="en-us">
<head>
    <meta charset="UTF-8">
    <title>Hello World HTML in python</title>
</head>
<body>
    <h1>HELLO IN PYTHON!!!</h1>
</body>
</html>
"""

html(code)
```
HTML CODE:
```html
<!DOCTYPE html>
<html lang="en-us">
<head>
    <meta charset="UTF-8">
    <title>Hello World HTML in python</title>
</head>
<body>
    <h1>HELLO IN PYTHON!!!</h1>
</body>
</html>
```
## 16. Type Script (ts)
This function makes you can run Type Script (ts) commands in python!!!

Use: `ts(tscode)`

Requisits: Npx in Node.js, you can download [here](https://nodejs.org/en/download) (in end, put NPM, to run react codes)

That is an example:
```python
# example
from isau import ts

code = """
let mensagem: string = 'Hello! In Ts + Python';
console.log(mensagem);
"""

ts(code)
```
TYPE SCRIPT CODE:
```ts
let mensagem: string = 'Hello In Ts + Python';
console.log(mensagem);
```
## 17. Ruby
This function makes you can run Ruby commands in python!!!

Use: `ruby(rubycode)`

Requisits: Ruby compiler, you can download [here](https://www.ruby-lang.org/en/documentation/installation/)

That is an example:
```python
# example
from isau import ruby

code = """
puts "Hello!!! In Python + Ruby"
"""

ruby(code)
```
RUBY CODE:
```ruby
puts "Hello!!! In Python + Ruby"
```
## 18. Rust
This function makes you can run Rust commands in python!!!

Use `rust(rustcode)`

Requisits: Rustc, you can download [here](https://rust-lang.org/learn/get-started/)

That is an example:
```python
# example
from isau import rust

code = """
fn main() {
    println!("Hello, in Rust + Python");
}
"""

rust(code)
```
RUST CODE:
```rust
fn main() {
    println!("Hello, in Rust + Python");
}
```
## 19. PHP
This function makes you can run PHP CLI commands in python!!! (Integration in HTML)

Use: `php(phpcode)`

Requisits: PHP CLI, you can download [here](https://www.php.net/downloads.php)

That is an example:
```python
# example
from isau import php

code = """
<?php
echo "Hello, in PHP + Python";
?>
"""
php(code)
```
PHP CODE:
```php
<?php
echo "Olá, Mundo!";
?>
```
## 20. Lua (Raw)
This function makes you can run Lua (Raw) commands in python!!!

Use: `lua(luacode)`

Requisits: Lua compiler, you can download [here](https://lua.org/download.html)

That is an example:
```python
# example
from isau import lua

code = """
print("Hello, in Lua + Python!!!!")
"""

lua(code)
```
LUA CODE:
```lua
print("Hello, in Lua + Python!!!!")
```
## 21. R
This function makes you can run R commands in python!!!

Use: `r(rcode)`

Requisits: Rscript, you can download [here](https://cran.r-project.org/mirrors.html)

That is an example:
```python
# example
from isau import r

code = """
print("Hello!!! In R + Python!!!")
"""

r(code)
```
R CODE:
```r
print("Hello!!! In R + Python!!!")
```
## 22. Go
This function makes you can run Go commands in python!!!

Use: `go(gocode)`

Requisits: Go compiler, you can download [here](https://go.dev/dl/)

That is an example:
```python
# example
from isau import go

code = """
package main

import "fmt"

func main() {
    fmt.Println("Hello, in GO + Python!!!!")
}
"""

go(code)
```
GO CODE:
```go
package main

import "fmt"

func main() {
    fmt.Println("Olá, Mundo!")
}
```
## 23. Nim
This function makes you can run Nim commands in python!!!

Use: `nim(nimcode)`

Requisits: Nim compiler, you can install [here](https://nim-lang.org/install.html)

That is an example:
```python
# example
from isau import nim

code = """
echo "Hello!!! In Nim + Python!!!"
"""

nim(code)
```
NIM CODE:
```nim
echo "Hello!!! In Nim + Python!!!"
```
## 24. Java
This function makes you can run Java commands in python!!!

Use: `java(javacode)`

Requisits: Java JDK, you can download [here ADOPTIUM](https://adoptium.net/en/temurin/releases)

That is an example:
```python
# example
from isau import java

code = """
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, in Java + Python");
    }
}
"""
java(code)
```
JAVA CODE:
```java
public class Main {
    public static void main(String[] args) {
        System.out.println("Hello, in Java + Python");
    }
}
```
## 25. Assembly
This function makes you can run Assembly commands in python!!! (NASM + MSIS2 + GCC)

Use: `asm(asmcode)`

Requisits: MSYS2, you can download [here, direct install](https://github.com/msys2/msys2-installer/releases/download/2026-09-27/msys2-x86_64-20260927.exe), gcc compilator in MSYS2 and NASM, that you can download [here](https://www.nasm.us/)

That is an example:
```python
# example
from isau import asm

code = """
section .data
    window_title db 'Hello!!!', 0
    message      db 'Hello World in Assembly + Python!!!!', 0

section .text
    global main
    extern MessageBoxA
    extern ExitProcess

main:
    sub rsp, 40                 

    mov rcx, 0                  
    lea rdx, [rel message]       
    lea r8,  [rel window_title]  
    mov r9,  0                  
    call MessageBoxA            
    mov rcx, 0                  
    call ExitProcess 
"""

asm(code)
```
ASSEMBLY CODE:
```nasm
section .data
    window_title db 'Hello!!!', 0
    message      db 'Hello World in Assembly + Python!!!!', 0

section .text
    global main
    extern MessageBoxA
    extern ExitProcess

main:
    sub rsp, 40                 

    mov rcx, 0                  
    lea rdx, [rel message]       
    lea r8,  [rel window_title]  
    mov r9,  0                  
    call MessageBoxA            
    mov rcx, 0                  
    call ExitProcess 
```
# And that is it!!!
To support, here in this email: isaac.legalzim10@gmail.com

# Download Links
[SQL SERVER 2025](https://www.microsoft.com/en-us/download/details.aspx?id=108836)

[SSMS DIRECT INSTALL](https://aka.ms/ssms/22/release/vs_SSMS.exe)

[MSYS2 DIRECT INSTALL](https://github.com/msys2/msys2-installer/releases/download/2026-09-27/msys2-x86_64-20260927.exe)

[DOTNET](https://dotnet.microsoft.com/en/download)

[NODE.JS](https://nodejs.org/en/download)

[RUBY](https://www.ruby-lang.org/en/documentation/installation/)

[PHP CLI](https://www.php.net/downloads.php)

[LUA](https://lua.org/download.html)

[RSCRIPT](https://cran.r-project.org/mirrors.html)

[GO](https://go.dev/dl/)

[NIM](https://nim-lang.org/install.html)
    
[JAVA JDK ADOPTIUM](https://adoptium.net/en/temurin/releases)

[NASM](https://www.nasm.us/)

# Credits
Credits to all creators of the languages used in code!!!

# I aceppt suggestions
If you want more languages or saw a issue, open a issue, I will fix all!!!

# Fact
A module that user can program in almost all languages was launched before GTA VI

# End
Thanks to all that will use the module!!!! Made by: IsaacLindo123 GitHub



