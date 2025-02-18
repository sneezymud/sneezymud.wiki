# Background

This is simply an optional way to develop against Sneezy's codebase, for those who don't want to use the Docker setup. While this is written specifically for WSL within Windows, it would basically work almost unmodified to set up a dev environment in a full installation of Linux or a Linux VM.

## Requirements

- A terminal app
  - Though you CAN use the built-in Windows Command Prompt or PowerShell terminals, you'll have a much better time if you don't.
  - I prefer the [new Windows Terminal](https://apps.microsoft.com/detail/9N0DX20HK701?hl=en-us&gl=US)

- Ensure WSL is enabled and set up correctly in your Windows OS: <https://learn.microsoft.com/en-us/windows/wsl/install>
  - WSL 2 is the current and only version you should use. Should be the default at this point also.

- Install a Linux distro in WSL

  Our [Docker setup](https://github.com/sneezymud/sneezymud-docker/) that compiles the code and builds/publishes the Docker images is still using Ubuntu Focal (20.04.6 LTS) and GCC-9. Because of this, Focal is the version the majority of people will want to develop on, as it'll guarantee the highest compatibility between their dev builds and the Docker builds.

  Easiest way to install it is through the [Microsoft Store](https://apps.microsoft.com/detail/9mttcl66cpxj?hl=en-US&gl=US).

  Can also install via command line:

    ```bash
    wsl --install Ubuntu-20.04
    ```

## Step-by-step

### Update OS Packages

Start up your Ubuntu installation in WSL if it's not already running, then do the following:

```bash
sudo apt update && sudo apt upgrade -y
```

### Install Development Packages

```bash
sudo apt install build-essential libboost-all-dev libmariadb-dev mariadb-server scons gdb pkgconf libcurl4-openssl-dev
```

- build-essential installs compilation tools like GCC
- libboost-all-dev and libmariadb-dev are C++ libraries used in Sneezy's code
- mariadb-server will host your dev MySQL server
- scons is a Python-based build system used to compile Sneezy's code, and isn't included in build-essential
- gdb is a C++ debugger that's invaluable for troubleshooting bugs
- pkgconf helps find packages like mariadb-server in other Linux distros, for people not using Ubuntu
- libcurl4-openssl-dev is a C++ API for the standard Linux curl package

⚠️⚠️⚠️ WARNING ⚠️⚠️⚠️

If you decided to use Ubuntu Jammy or higher (so version >= 22.xx), the default version of the gcc compiler installed will be v.10 or higher. When the game is compiled with gcc v.10+, for some reason the compiler decides it doesn't need the `crypt` library and you'll get a crash as soon as you try to input your password when logging into your game instance.

A couple ways to avoid this (any one will do):

- *My preference*: Install gcc v.9 and use that version specifically to compile (see instructions below for examples of compiling with a specific version)

    ```bash
    sudo apt install gcc-9
    ```

- Force gcc v.10+ to include the `crypt` library by adding the following somewhere in the `code/SConstruct` file:

    ```python
    env.Append(LINKFLAGS=['-Wl,--no-as-needed'])
    ```

- Install and compile with the clang compiler instead (again, see compilation instructions below):

    ```bash
    sudo apt install clang
    ```

- Start over completely using Ubuntu Focal instead

⚠️⚠️⚠️ END OF WARNING ⚠️⚠️⚠️

### Install Newer Git

- I do this separately because the version provided by Ubuntu is usually quite a ways behind the latest stable version
- More info: <https://git-scm.com/download/linux>

```bash
sudo add-apt-repository ppa:git-core/ppa
sudo apt update && sudo apt upgrade -y
```

### Configure Git

```bash
git config --global user.name "Your Name"
git config --global user.email "email@example.com"
git config --global core.autocrlf input
git config --global core.excludesfile ~/.gitignore_global && touch ~/.gitignore_global && echo ".vscode" >> ~/.gitignore_global
```

- The user name and email are just to add identifying info to your commits
- The autocrlf setting will prevent Windows from changing Linux LFs to Windows CRLFs and causing tons of changes to suddenly appear in your repo
- The excludesfile will allow you to add files to the repo without actually tracking them in git. Useful for things like user-specific settings files, such as the `.vscode` folder the command adds.

### Clone The Repo

What you do here primarily depends on your development goals.

Creating/pushing to branches in the [main SneezyMUD repo](https://github.com/sneezymud/sneezymud) is restricted to members of the [SneezyMUD Hackers](https://github.com/orgs/sneezymud/teams/hackers) GitHub team.

- Therefore, if you want to push changes to the live server you have two options:

  1) Create a fork of the repo on GitHub and clone that down to your local machine. When you're ready to merge changes to the main repo:
     1. Push the commits to your fork first
     2. Submit a PR to the main repo from the branch on your fork

  2) Join the [SneezyMUD Discord](https://discord.gg/yTTtDcam) and request membership in the Hackers team. Once on the team, just clone the main repo itself as you'll be able to push branches directly to it instead of using a fork. You'll also be able to help review and approve others' PRs, which is always appreciated.

- If you just want to look through the code or make local dev builds without committing to the main repo, just clone the main repo

Either way, when you've decided which repo you're cloning, do the following (replacing `<account>` in the command):

```bash
mkdir -p ~/source/repos && cd ~/source/repos
git clone https://github.com/<account>/sneezymud && cd sneezymud
```

### Set Up Dev Database

MariaDB is an open-source fork of MySQL, but they're functionally the same. The MariaDB server should have started automatically after installing the package earlier.

#### Confirm MariaDB Server Running

```bash
sudo systemctl status mariadb
```

should result in:

```bash
● mariadb.service - MariaDB 10.3.38 database server
Loaded: loaded (/lib/systemd/system/mariadb.service; enabled; vendor preset: enabled)
Active: active (running) since Mon 2024-01-08 17:49:21 MST; 3s ago
  ...more stuff
```

If you get an error about systemctl here, your version of Linux in WSL likely doesn't support systemd by default. Either install the newest version of Ubuntu Focal for WSL (as linked above) or follow the instructions [here](https://learn.microsoft.com/en-us/windows/wsl/systemd) to enable systemd

#### Create Required Databases

```bash
sudo mariadb -e "create database sneezy; create database immortal;"
```

- You can use `mysql` and `mariadb` interchangeably

#### Create Database User

You need a database user account for yourself with appropriate permissions. **Make sure to replace \<username\> below with your actual Linux username**.

```bash
sudo mariadb -e "create user '<username>'@'localhost'; grant all on sneezy.* to '<username>'@'localhost'; grant all on immortal.* to '<username>'@'localhost';"
```

- Since this is purely a development database running only inside WSL a password isn't really necessary

#### Seed Database

You should already be in the project root folder from the `git clone` stuff above, but double check before pasting this entire block to the terminal and executing it:

```bash
for db in immortal sneezy ; do
  for phase in tables views data ; do
      [ -d "_Setup-data/sql_$phase/$db" ] || continue ;
      for sql in _Setup-data/sql_$phase/$db/*.sql ; do
          echo "loading '$sql'" ;
          mysql $db < $sql ;
      done ;
  done ;
done ;
```

On success your dev database will contain the latest dump from the live server.

### Editing the Code

I use [VS Code](https://code.visualstudio.com/Download) with various extensions and think it works well. Things like Vim or EMacs work fine too if one has experience with and preference for those.

Your local copy of the code is stored inside the WSL filesystem (important for performance), so editing it with VS Code requires using the [VS Code WSL Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl).

Once that extension is installed type `code .` from the root project folder to open the project in VS Code from within WSL.

Then simply edit code as desired and, when ready, compile as detailed below from either the built-in VS Code terminal or the Windows Terminal app.

Aside from the WSL extension, you'll want one of the following extensions to provide code completion/error checking:

- [Official C/C++ Extension by Microsoft](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools): Easier to configure but quite a bit slower and provides less overall info

- [Clangd](https://marketplace.visualstudio.com/items?itemName=llvm-vs-code-extensions.vscode-clangd): My preferred choice - provides more/more useful info and is much faster than Microsoft's extension, but requires some additional setup:

  - Install the clangd package inside WSL

    ```bash
    sudo apt install clangd
    ```

  - Generate a `compile_commands.json` file in the root project folder

    Can be done via `scons` by adding the following somewhere below the `Environment()` call in the `code/SConstruct` file:

    ```python
    env.Tool('compilation_db')
    env.Alias("compiledb", env.CompilationDatabase('../compile_commands.json'))
    ```

    - I like to keep a stash containing just this change so I can apply the stash whenever I need to generate a new file, then revert it to avoid committing the change to the repo

    Then, running the normal compilation command with the `compiledb` target included at the end will generate the file:

    ```bash
    scons -C code -j`nproc` [option flags] sneezy compiledb
    ```

  - Add a `.clangd` file to the root project folder. [Here's a link](https://gist.github.com/drewhershey/339137b2206abfff0750c1968f8085a2) to the config I've settled on after a lot of tweaking. However this might be overkill for most people, as it's geared around best practices and will produce a ton of warnings.

  - Make sure to add the files and the clangd cache/indexes to your global .gitignore:

    ```bash
    echo "compile_commands.json" >> ~/.gitignore_global
    echo ".clangd" >> ~/.gitignore_global
    echo ".cache" >> ~/.gitignore_global
    echo "**/.clangd/**" >> ~/.gitignore_global
    ```

### Configure VS Code Workspace

VS Code will work much better if you configure the project workspace a bit by creating a new folder called `.vscode` in the project root, then adding the following files/contents to it:

- `c_cpp_properties.json`:

  ```json
  {
    "configurations": [
      {
        "cStandard": "c17",
        "compilerArgs": ["-Wno-pragma-once-outside-header"],
        "compilerPath": "/usr/bin/g++",
        "cppStandard": "c++17",
        "includePath": [
          "${workspaceFolder}/code/code",
          "${workspaceFolder}/code/code/**"
        ],
        "intelliSenseMode": "linux-gcc-x64",
        "name": "Linux"
      }
    ],
    "version": 4
  }
  ```

- `settings.json`:

  ```json
  {
    "git.autoRepositoryDetection": "openEditors",
    "git.detectSubmodules": false,
    "git.ignoredRepositories": ["../code/libs/json"],
  }
  ```

- `launch.json` (for debugging):

  ```json
  {
    "version": "0.2.0",
    "configurations": [
      {
        "name": "Debug",
        "type": "cppdbg",
        "request": "launch",
        "program": "${workspaceFolder}/code/sneezy",
        "args": [],
        "stopAtEntry": false,
        "cwd": "${workspaceFolder}",
        "environment": [],
        "externalConsole": false,
        "MIMode": "gdb",
        "setupCommands": [
          {
            "description": "Enable pretty-printing for gdb",
            "text": "-enable-pretty-printing",
            "ignoreFailures": true
          }
        ]
      }
    ]
  }
  ```

- `tasks.json` (for compiling):

  ```json
  {
    "version": "2.0.0",
    "tasks": [
      {
        "label": "Build:Dev",
        "type": "shell",
        "command": "scons -C code -j`nproc` debug=1 sanitize=1 olevel=0 sneezy",
        "group": {
          "kind": "build",
          "isDefault": true
        },
        "problemMatcher": {
          "owner": "cpp",
          "fileLocation": ["relative", "${workspaceFolder}"],
          "pattern": {
            "regexp": "^(.*):(\\d+):(\\d+):\\s+(warning|error):\\s+(.*)$",
            "file": 1,
            "line": 2,
            "column": 3,
            "severity": 4,
            "message": 5
          }
        }
      },
      {
        "label": "Build:Prod",
        "type": "shell",
        "command": "scons -C code -j`nproc` harden=1 sanitize=1 olevel=2 sneezy",
        "group": {
          "kind": "build",
          "isDefault": true
        },
        "problemMatcher": {
          "owner": "cpp",
          "fileLocation": ["relative", "${workspaceFolder}"],
          "pattern": {
            "regexp": "^(.*):(\\d+):(\\d+):\\s+(warning|error):\\s+(.*)$",
            "file": 1,
            "line": 2,
            "column": 3,
            "severity": 4,
            "message": 5
          }
        }
      }
    ]
  }
  ```

### Compiling and Running

To compile the code it's possible to utilize the Makefile in the repo, but it's somewhat outdated. I'd recommend invoking the `scons` command directly as detailed below.

You can also compile from VS Code using the `tasks.json` file I outlined above in the VS Code configuration section: `ctrl + shift + p` to open the command palette, followed by `Run Task`, then selecting the desired build type.

The most basic compilation command is:

```bash
scons -C code -j`nproc` sneezy
```

- The `-C` flag tells it to run from the `code` folder, which is where the SConstruct file is located.
- The `-j` flag tells it how many CPU cores to use for compilation, with ``` `nproc` ``` evaluating to your maximum available CPU core count.
- The `sneezy` argument tells it to build the main sneezy binary.

You can pass flags to customize the compile command. The possible options are detailed in the `code/SConstruct` file, but the most important ones are:

- `CXX=<compiler>`: Specify the compiler to use, if you need to use a specific compiler or version of a compiler. If not included your system's default compiler will be used.
  - For example, `CXX=g++-9` will use g++-9 instead of the default g++ version, or `CXX=clang` will use the default clang version installed (if any).
- `olevel=<level>`: Specify the optimization level to use.
  - `0` compiles the fastest and provides the most debug info in exchange for slower runtime performance
  - `2` is the most optimized and therefore will result in faster runtime performance but will strip out most debug info and take much longer compile
  - There are others but I generally switch between these two as needed
- `debug=<1/0>`: Whether to enable certain debug features and runtime checks
- `sanitize=<1/0>`: Whether to enable AddressSanitizer, a tool that helps debug runtime crashes. Very useful both during development and in a production build.

- Examples:

  - Compile with g++-9 with optimizations at level 0 and debug on:

      ```bash
      scons -C code -j`nproc` CXX=g++-9 olevel=0 debug=1 sneezy
      ```

  - Compile with clang with optimizations at level 2:

      ```bash
      scons -C code -j`nproc` CXX=clang olevel=2 sanitize=1 sneezy
      ```

✅ For compiling the code during development/testing you'll most likely want to use this combination of options (adding the CXX flag if you need to use a specific compiler/version):

```bash
scons -C code -j`nproc` olevel=0 debug=1 sanitize=1 sneezy`
```

⚠️ Make sure you run the command from the root project folder, and not from within the `code` folder.

- This will use the default values for the `sneezy.cfg` file, which is generally the easiest option.
- If you compile from within `code` you'll have to configure a custom `sneezy.cfg` file.

Once compilation/linking is complete run the game from the root project folder by typing:

  ```bash
  code/sneezy
  ```

- The game can safely be shut down via `ctrl-C` once running.
- You can ignore all the LeakSanitizer reports that appear after shutting it down, unless you want to tackle fixing memory leaks

- Once the game is running, connect to via telnet or any MUD client (Mudlet, etc) at `localhost:7900` and play as normal
  - The first character created on a fresh instance is automatically made a level 60 immortal with all powers

### Debugging

Being able to break during code execution, examine values, and step through line by line is invaluable for debugging.

Two primary ways I debug:

1) Through VS Code

    If you configure VS Code like I described above, the `launch.json` file will allow you to run the game from inside VS Code in the `Run and Debug` section of the sidebar, letting you visually set breakpoints in the code to examine values and step through it. This is by far the nicer experience, in my opinion.

2) Using GDB in a terminal

    GDB is the standard C++ debugger in Linux and should've been installed as part of the earlier steps.

    To run the game inside the debugger, start it up as follows from the root project folder:

    ```bash
    gdb -ex run code/sneezy
    ```

    From there, pause code execution with `ctrl-C`, then use GDB commands as desired. Common ones are:

    ```text
    continue - continue code execution after pausing
    next - step over the next line of code
    step - step into the next function call
    finish - finish the current function call and go back up call stack
    break - set a breakpoint (e.g. break cmd_bash.cc:20 or break TBeing::doBash)
    print - print the value of a variable to the console
    look - see the code surrounding the current line
    ```

    - These can all be abbreviated

    - If you're noticing values being optimized out while examining them during debugging, try compiling with optimizations turned completely off (olevel=0 in your compilation command)

    - For a greatly improved GDB experience, I recommend using [GDB Dashboard](https://github.com/cyrus-and/gdb-dashboard). Simply copy the `.gdbinit` file from that repo to your home folder in WSL and enjoy.
