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
**Warn:** Some commands (like cls) don't run and (cls) print a gliched charcher in screen

## 8. Batch (Multiple command lines) [Added in 2.0]
This function makes you can run multiple commands lines commands in python!!!

Use: `batch(command)`

Requisits: Windows x64 or X86

That is an example:
```python
# example
from isau import batch

code = """
@echo off
title Python Program in Isau 2.0
rem to use blue color and white text
color 17

echo Hellooo
cd C:\Users\%USERPROFILE%\OneDrive\Desktop
rem To create or add a info in a archive (like "a" in python), just one arrow ">" overwrites the archive (like "w" in python)
echo Hello in my log >> hello.log
pause
"""

batch(code)
```
BATCH CODE:
```batch
@echo off
title Python Program in Isau 2.0
rem to use blue color and white text
color 17

echo Hellooo
cd C:\Users\%USERPROFILE%\OneDrive\Desktop
rem To create or add a info in a archive (like "a" in python), just one arrow ">" overwrites the archive (like "w" in python)
echo Hello in my log >> hello.log
pause
```

**Warn:** Some commands (like cls) don't run and print a gliched charcher in screen

## 9. VBS (Visual Basic Script)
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
## 10. C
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
## 11. C++ (cpp)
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
## 12. C# (cs)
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
## 13. JavaScript (Windows Script Host) [Added in 2.0.0]
This function makes you can run JavaScript (Windows Script Host (WSH)) in python!!!

Use: `jswsh(jscode, use_wscript=True)`

Requisits: Windows x64 or X86

That is an example:
```python
# example
from isau import jswsh

code = """
// You make comments with two bars
// And to make variables, use "var"
var shell = WScript.CreateObject("WScript.Shell")

// And you create popups like this:
// Use: shell.Popup("Text", Time, "Title", Icon number)
shell.Popup("Hello!!", 10, "Python says:", 48)
"""

jswsh(code)
```
WSH JS CODE:
```javascript
// You make comments with two bars
// And to make variables, use "var"
var shell = WScript.CreateObject("WScript.Shell")

// And you create popups like this:
// Use: shell.Popup("Text", Time, "Title", Icon number)
shell.Popup("Hello!!", 10, "Python says:", 48)
```


## 13.1. JavaScript (Node.js)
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
## 14. React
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
## 15. Hta [Addedd in 2.0]
This function makes you can run hta (Window in Internet Explorer 1-6 (depends if your system is newer or older)) in python!!!

Use: `hta(htacode)`

Requisits: Windows x64 or X86

That is an advanced example:
```python
# example
from isau import hta

code = """
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Secure HTA Example - Restricted Kiosk Mode</title>

    <HTA:APPLICATION 
        ID="SecureHTAApp"
        APPLICATIONNAME="SecureHTAExample"
        BORDER="none"
        BORDERSTYLE="normal"
        CAPTION="yes"
        SYSMENU="no"
        MAXIMIZEBUTTON="no"
        MINIMIZEBUTTON="no"
        SHOWINTASKBAR="yes"
        SINGLEINSTANCE="yes"
        WINDOWSTATE="maximize"
        SELECTION="no"
        CONTEXTMENU="no"
    />

    <style>
        * {
            user-select: none;
            -ms-user-select: none;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #1e1e2e;
            color: #cdd6f4;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
        }
        .card {
            background: #313244;
            padding: 30px 40px;
            border-radius: 10px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.5);
            text-align: center;
            max-width: 500px;
        }
        button {
            margin-top: 20px;
            padding: 10px 20px;
            font-size: 14px;
            background-color: #f38ba8;
            color: #11111b;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
        }
        button:hover {
            background-color: #eba0ac;
        }
    </style>

    <script language="VBScript">
        Option Explicit
        Dim CanClose
        ' SHA-256 hash for the default password "CENSURED" (avoids plain-text credentials in source code)
        Const ADMIN_PASSWORD_HASH = "70a363afa7edc39fca17f107bf7ac2ac5147276ad2c0fb1e59e49131c8d6f8b8"

        CanClose = False

        Sub Window_OnLoad()
            EnforceFullscreen
            ' Continuous watchdog loop to retain focus and fullscreen dimensions
            window.setInterval "WatchdogLoop", 250
        End Sub

        Sub EnforceFullscreen()
            On Error Resume Next
            window.moveTo 0, 0
            window.resizeTo screen.availWidth, screen.availHeight
        End Sub

        Sub WatchdogLoop()
            If Not CanClose Then
                window.focus()
                EnforceFullscreen
            End If
        End Sub

        ' Intercept standard window close attempts
        Sub Window_OnBeforeUnload()
            If Not CanClose Then
                window.event.returnValue = "Action blocked by application security policy."
            End If
        End Sub

        ' Relaunch the HTA immediately if terminated without authorization
        Sub Window_OnUnload()
            If Not CanClose Then
                Dim objShell, htaPath
                Set objShell = CreateObject("WScript.Shell")
                htaPath = Replace(document.location.pathname, "/", "\")
                If Left(htaPath, 1) = "\" Then htaPath = Mid(htaPath, 2)
                objShell.Run "mshta.exe """ & htaPath & """", 1, False
            End If
        End Sub

        ' Compute SHA-256 hash using native Windows .NET COM classes
        Function ComputeSHA256(plainText)
            Dim enc, bytes, sha256, hashBytes, i, hexStr
            Set enc = CreateObject("System.Text.UTF8Encoding")
            Set sha256 = CreateObject("System.Security.Cryptography.SHA256Managed")
            
            bytes = enc.GetBytes_4(plainText)
            hashBytes = sha256.ComputeHash_2((bytes))
            
            hexStr = ""
            For i = 1 To LenB(hashBytes)
                hexStr = hexStr & Right("0" & LCase(Hex(AscB(MidB(hashBytes, i, 1)))), 2)
            Next
            ComputeSHA256 = hexStr
        End Function

        ' Validate password hash before allowing the window to close
        Sub RequestExit()
            Dim inputPassword
            inputPassword = InputBox("Enter the administrator password to exit:", "Authentication Required")
            
            If inputPassword = "" Then Exit Sub
            
            If ComputeSHA256(inputPassword) = ADMIN_PASSWORD_HASH Then
                CanClose = True
                window.close()
            Else
                MsgBox "Incorrect password. Termination denied.", 16, "Access Denied"
            End If
        End Sub
    </script>

    <script language="JavaScript">
        // Block common keyboard shortcuts (Alt+F4, F5, F11, F12, Ctrl+W, Ctrl+U, etc.)
        document.onkeydown = function(e) {
            e = e || window.event;
            var key = e.keyCode || e.which;

            // Alt + F4 (115), F5 (116), F11 (122), or F12 (123)
            if ((e.altKey && key === 115) || key === 116 || key === 122 || key === 123) {
                e.returnValue = false;
                return false;
            }

            // Block Ctrl combinations (W, R, U, P, S, N)
            if (e.ctrlKey && (key === 87 || key === 82 || key === 85 || key === 80 || key === 83 || key === 78)) {
                e.returnValue = false;
                return false;
            }
        };
    </script>
</head>
<body>
    <div class="card">
        <h2>Protected Environment (HTA)</h2>
        <p>This window blocks exit shortcuts, enforces continuous focus, and requires SHA-256 password verification to close.</p>
        <button onclick="RequestExit()">Exit Application</button>
    </div>
</body>
</html>
"""

hta(code)

```
HTA CODE:
```hta
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>Secure HTA Example - Restricted Kiosk Mode</title>

    <HTA:APPLICATION 
        ID="SecureHTAApp"
        APPLICATIONNAME="SecureHTAExample"
        BORDER="none"
        BORDERSTYLE="normal"
        CAPTION="yes"
        SYSMENU="no"
        MAXIMIZEBUTTON="no"
        MINIMIZEBUTTON="no"
        SHOWINTASKBAR="yes"
        SINGLEINSTANCE="yes"
        WINDOWSTATE="maximize"
        SELECTION="no"
        CONTEXTMENU="no"
    />

    <style>
        * {
            user-select: none;
            -ms-user-select: none;
        }
        body {
            font-family: 'Segoe UI', Tahoma, Geneva, Verdana, sans-serif;
            background-color: #1e1e2e;
            color: #cdd6f4;
            display: flex;
            flex-direction: column;
            align-items: center;
            justify-content: center;
            height: 100vh;
            margin: 0;
            overflow: hidden;
        }
        .card {
            background: #313244;
            padding: 30px 40px;
            border-radius: 10px;
            box-shadow: 0 10px 25px rgba(0,0,0,0.5);
            text-align: center;
            max-width: 500px;
        }
        button {
            margin-top: 20px;
            padding: 10px 20px;
            font-size: 14px;
            background-color: #f38ba8;
            color: #11111b;
            border: none;
            border-radius: 5px;
            cursor: pointer;
            font-weight: bold;
        }
        button:hover {
            background-color: #eba0ac;
        }
    </style>

    <script language="VBScript">
        Option Explicit
        Dim CanClose
        ' SHA-256 hash for the default password "CENSURED" (avoids plain-text credentials in source code)
        Const ADMIN_PASSWORD_HASH = "70a363afa7edc39fca17f107bf7ac2ac5147276ad2c0fb1e59e49131c8d6f8b8"

        CanClose = False

        Sub Window_OnLoad()
            EnforceFullscreen
            ' Continuous watchdog loop to retain focus and fullscreen dimensions
            window.setInterval "WatchdogLoop", 250
        End Sub

        Sub EnforceFullscreen()
            On Error Resume Next
            window.moveTo 0, 0
            window.resizeTo screen.availWidth, screen.availHeight
        End Sub

        Sub WatchdogLoop()
            If Not CanClose Then
                window.focus()
                EnforceFullscreen
            End If
        End Sub

        ' Intercept standard window close attempts
        Sub Window_OnBeforeUnload()
            If Not CanClose Then
                window.event.returnValue = "Action blocked by application security policy."
            End If
        End Sub

        ' Relaunch the HTA immediately if terminated without authorization
        Sub Window_OnUnload()
            If Not CanClose Then
                Dim objShell, htaPath
                Set objShell = CreateObject("WScript.Shell")
                htaPath = Replace(document.location.pathname, "/", "\")
                If Left(htaPath, 1) = "\" Then htaPath = Mid(htaPath, 2)
                objShell.Run "mshta.exe """ & htaPath & """", 1, False
            End If
        End Sub

        ' Compute SHA-256 hash using native Windows .NET COM classes
        Function ComputeSHA256(plainText)
            Dim enc, bytes, sha256, hashBytes, i, hexStr
            Set enc = CreateObject("System.Text.UTF8Encoding")
            Set sha256 = CreateObject("System.Security.Cryptography.SHA256Managed")
            
            bytes = enc.GetBytes_4(plainText)
            hashBytes = sha256.ComputeHash_2((bytes))
            
            hexStr = ""
            For i = 1 To LenB(hashBytes)
                hexStr = hexStr & Right("0" & LCase(Hex(AscB(MidB(hashBytes, i, 1)))), 2)
            Next
            ComputeSHA256 = hexStr
        End Function

        ' Validate password hash before allowing the window to close
        Sub RequestExit()
            Dim inputPassword
            inputPassword = InputBox("Enter the administrator password to exit:", "Authentication Required")
            
            If inputPassword = "" Then Exit Sub
            
            If ComputeSHA256(inputPassword) = ADMIN_PASSWORD_HASH Then
                CanClose = True
                window.close()
            Else
                MsgBox "Incorrect password. Termination denied.", 16, "Access Denied"
            End If
        End Sub
    </script>

    <script language="JavaScript">
        // Block common keyboard shortcuts (Alt+F4, F5, F11, F12, Ctrl+W, Ctrl+U, etc.)
        document.onkeydown = function(e) {
            e = e || window.event;
            var key = e.keyCode || e.which;

            // Alt + F4 (115), F5 (116), F11 (122), or F12 (123)
            if ((e.altKey && key === 115) || key === 116 || key === 122 || key === 123) {
                e.returnValue = false;
                return false;
            }

            // Block Ctrl combinations (W, R, U, P, S, N)
            if (e.ctrlKey && (key === 87 || key === 82 || key === 85 || key === 80 || key === 83 || key === 78)) {
                e.returnValue = false;
                return false;
            }
        };
    </script>
</head>
<body>
    <div class="card">
        <h2>Protected Environment (HTA)</h2>
        <p>This window blocks exit shortcuts, enforces continuous focus, and requires SHA-256 password verification to close.</p>
        <button onclick="RequestExit()">Exit Application</button>
    </div>
</body>
</html>
```
**OBS: DON'T RUN THIS EXAMPLE CODE DON'T KNOWING THE PASSWORT (that is `isaupassadmin1013209`), IF YOU DON'T KONOW, RUN A SIMPLE CHARCHERS IN THE HTA THAT YOU ALREADY CAN PROGRAM IN THIS LANGUAGE (like this `Helllooooooo`) AND IF YOUR COMPUTER IS DAMAGED BY THE CODE, I DON'T TAKE ANY RESPONSABILITY FOR ANYTHING!!!!.**

## 15.1. CSS (Cascading Style Sheets)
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
## 16. Html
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
## 17. Type Script (ts)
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
## 18. Ruby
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
## 19. Rust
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
## 20. PHP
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
## 21. Lua (Raw)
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
## 22. R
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
## 23. Go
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
## 24. Nim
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
## 25. Java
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
## 26. Assembly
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



