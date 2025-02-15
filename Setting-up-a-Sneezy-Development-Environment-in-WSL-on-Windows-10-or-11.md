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
    ```
    wsl --install Ubuntu-20.04
    ```

## Step-by-step

Start up your Ubuntu installation in WSL if it's not already running, then do the following:

1. Update OS packages:

    ```
    sudo apt update && sudo apt upgrade -y
    ```

2. Install packages needed for development:

    ```
    sudo apt install build-essential libboost-all-dev libmariadb-dev mariadb-server scons gdb
    ```

    - build-essential installs compilation tools like GCC
    - libboost-all-dev and libmariadb-dev are C++ libraries used in Sneezy's code
    - mariadb-server will host your dev MySQL server
    - scons is a Python-based build system used to compile Sneezy's code, and isn't included in build-essential
    - gdb is a C++ debugger that's invaluable for troubleshooting bugs

    ⚠️ **HEADS UP** ⚠️ 

    If you decided to use Ubuntu Jammy or higher (so version >= 22.xx), the default version of the gcc compiler installed will be v.10 or higher. When the game is compiled with gcc v.10+, for some reason the compiler decides it doesn't need the `crypt` library and you'll get a crash as soon as you try to input your password when logging into your game instance.

    A couple ways to avoid this (any one will do):

    1) Install gcc v.9 and use that version specifically to compile (see instructions below for examples of compiling with a specific version)
       ```
       sudo apt install gcc-9
       ```

    2) Force gcc v.10+ to include the `crypt` library by adding the following somewhere in the `code/SConstruct` file:
       ```
       env.Append(LINKFLAGS=['-Wl,--no-as-needed'])
       ```
    3) Install and compile with the clang compiler instead (again, see compilation instructions below):
       ```
       sudo apt install clang
       ```

    4) Start over completely using Ubuntu Focal instead

    ⚠️ **HEADS UP** ⚠️ 

3. Install newer Git

    - I do this separately because the version provided by Ubuntu is usually quite a ways behind the latest stable version
    - See: <https://git-scm.com/download/linux>

    ```
    sudo add-apt-repository ppa:git-core/ppa
    sudo apt update && sudo apt upgrade -y
    ```

4. Configure Git

    ```
    git config --global user.name "Your Name"
    git config --global user.email "email@example.com"
    git config --global core.autocrlf input
    git config --global core.excludesfile ~/.gitignore_global && touch ~/.gitignore_global && echo ".vscode" >> ~/.gitignore_global
    ```
    - The user name and email are just to add identifying info to your commits
    - The autocrlf setting will prevent Windows from changing Linux LFs to Windows CRLFs and causing tons of changes to suddenly appear in your repo
    - The excludesfile will allow you to add files to the repo without actually tracking them in git. Useful for things like user-specific settings files, such as the `.vscode` folder the command adds.

5. Clone the repo

    - Depending on your development goals, you can do this a couple different ways:
      - If you plan to submit PRs to the [main sneezymud repo](https://github.com/sneezymud/sneezymud) you'll likely want to create a fork of the repo on GitHub and clone that down to WSL. This will allow you to push commits up to your fork then submit a PR to the sneezymud repo from there, as by default pushing to branches within the main repo is prevented.
        - Alternatively, there's a ["SneezyMUD Hackers" team](https://github.com/orgs/sneezymud/teams/hackers) in the SneezyMUD GitHub org you can request membership in, which gives access to push branches directly to the main sneezymud repo instead of using a fork, and also allows you to review and approve others' PRs. Ask on Discord if interested.
      - If you just want to look through the code or make local dev builds without committing to the main repo, the easiest thing is to just clone the main repo:

        ```
        mkdir -p ~/source/repos
        cd ~/source/repos
        git clone https://github.com/sneezymud/sneezymud
        ```

6. Set up dev database

    - MariaDB is an open-source fork of MySQL, but they're functionally the same. The MariaDB server should have started automatically after installing the package earlier.

    - Confirm it's running:

      ```
      sudo systemctl status mariadb
      ```
      should result in:

      ```
      ● mariadb.service - MariaDB 10.3.38 database server
      Loaded: loaded (/lib/systemd/system/mariadb.service; enabled; vendor preset: enabled)
      Active: active (running) since Mon 2024-01-08 17:49:21 MST; 3s ago
        ...
      ```

      - If you get an error about systemctl here, your version of Linux in WSL likely doesn't support systemd by default. Either install the newest version of Ubuntu Focal for WSL (as linked above) or follow the instructions [here](https://learn.microsoft.com/en-us/windows/wsl/systemd) to enable systemd

    - Create required databases:

      ```
      sudo mariadb -e "create database sneezy; create database immortal;"
      ```

      - You can use `mysql` and `mariadb` interchangeably

    - Create a database user for yourself and give it permissions **(making sure to replace \<username\> below with your actual Linux username)**:

      ```
      sudo mariadb -e "create user '<username>'@'localhost'; grant all on sneezy.* to '<username>'@'localhost'; grant all on immortal.* to '<username>'@'localhost';"
      ```

        - Since this is purely a development database running only inside WSL a password isn't really necessary

    - Seed the database (you should already be in the project root folder from the `git clone` stuff above, but double check) by pasting this entire block to the terminal and executing it:

      ```
      for db in immortal sneezy ; do
        for phase in tables views data ; do
            [ -d "_Setup-data/sql_$phase/$db" ] || continue
            for sql in _Setup-data/sql_$phase/$db/*.sql ; do
                echo "loading '$sql'"
                mysql $db < $sql
            done
        done
      done
      ```

7. Editing the Code

    - I recommend VS Code with various extensions for optimal development experience. Things like Vim or EMacs work fine too if one has experience with and preference for those.
    - To open the code in VS Code from inside WSL, make sure the [VS Code WSL Extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-wsl) is installed, then type `code .` from the project root in your WSL terminal.
    - Edit code as desired and, when ready, compile as detailed below from either the built-in VS Code terminal or the Windows Terminal app to test it out.
    - Other recommended VS Code extensions
      - [Official C/C++ Extension by Microsoft](https://marketplace.visualstudio.com/items?itemName=ms-vscode.cpptools)
      - While that's really all you need to get started, if you'd like better and faster code linting, you'll likely want to get the [Clangd](https://marketplace.visualstudio.com/items?itemName=llvm-vs-code-extensions.vscode-clangd) extension set up, with a clangd server running inside your WSL. That's beyond the scope of this doc though.
    - You'll definitely want to configure the project workspace in VS Code a bit by creating a new folder called `.vscode` in the project root, then adding the following files/contents to it:
      - `c_cpp_properties.json`:

        ```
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
        
        ```
        {
          "git.autoRepositoryDetection": "openEditors",
          "git.detectSubmodules": false,
          "git.ignoredRepositories": ["../code/libs/json"],
        }
        ```

8. Compiling and Running

    - If you're developing in Ubuntu Focal compiling a dev build is as easy as typing `make` from the root project folder. That will begin the compilation using the defaults defined in the `code/SConstruct` file.
      - The command actually being run is:

        ```
        scons -C code -j`nproc` sneezy
        ```

        The -j flag tells it how many CPU cores to use for compilation, with \`nproc\` evaluating to your maximum available core count.
    - You can modify those defaults either by changing the SConstruct file and saving it or passing override flags into the compile command.
      - For example, to compile with a specific compiler/version with optimization turned completely off:

        ```
        scons -C code -j`nproc` CXX=g++-9 olevel=0 sneezy
        ```
      - Or compile with clang-17 with optimizations at level 2:
        ```
        scons -C code -j`nproc` CXX=clang++-17 olevel=2 sneezy
        ```

    - Make sure you're running these commands from the root project folder, and not from within the `code` folder. This will use the default values for the `sneezy.cfg` file, which is generally the easiest option. If you compile from within `code` you'll have to configure a custom `sneezy.cfg` file.

    - Once compilation/linking is done you can start the game by typing `code/sneezy` from the root project folder. The game can safely be shut down via `ctrl-C` once running. (You can ignore all the LeakSanitizer reports that appear after shutting it down, unless you want to tackle fixing memory leaks)

    - Connect to your local instance of the game via telnet or any MUD client (Mudlet, etc) at `localhost:7900` to test stuff out in-game. The first character created on a fresh instance is automatically made a level 60 immortal with all powers.

9. Debugging

    - Being able to break during code execution, examine values, and step through line by line is invaluable for debugging. GDB is the standard C++ debugger in Linux and should've been installed as part of the earlier steps.
    - To run the game inside the debugger, start it up as follows from the root project folder:

      ```
      gdb -ex run code/sneezy
      ```

    - From there, pause code execution with `ctrl-C`, then use GDB commands as desired. Common ones are:

      ```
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

    - It should be possible to get compilation and debugging set up through VS Code's UI, but it's enough of a hassle that I've been content to just use VSC for editing while doing compilation/debugging from the terminal. If one got this figured out, though, the debugging experience would be greatly improved.
    - For a greatly improved GDB experience, I recommend using [GDB Dashboard](https://github.com/cyrus-and/gdb-dashboard). Simply copy the `.gdbinit` file from that repo to your home folder in WSL and enjoy.
