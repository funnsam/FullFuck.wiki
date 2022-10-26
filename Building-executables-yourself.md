# How to build the executables yourself
## Prerequests
- build-essential for Linux or WSL / GnuWin for Windows
- Go compiler (1.19 or newer)
- Git
- Basic knowledge of Bash / CMD / PowerShell + Basic programming knowledge

## Steps
1. Use git to clone this:
    - `git clone https://github.com/funnsam/FullFuck.git`
    - This should create a folder named FullFuck in your current directory
2. Build it
    - ```bash
      cd FullFuck
      make
      ```
    - This will produce ffk.exe, ffkr.exe, ffk, ffkr, ffkd, ffkdr depending your platform
3. Install it
    - You can move it somewhere else first
    - Add it to PATH
4. Enjoy using it
    - Now you can run it wherever you want it to

## Cross compiling
Before building it, do the following:
```bash
go env -w GOOS [the-os]
go env -w GOARCH [the-architecture]
```
For every combination of OS and Architectures, do `go tool dist list`