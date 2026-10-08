![Showing a representation of a file with the file structure and content.](https://cdn-images.tryhackme.com/user-uploads/68baea2454c82afe90fd7020/room-content/68baea2454c82afe90fd7020-1788418650405.png)

_The first door is sealed, but you notice a terminal next to it. You manage to extract the binary running the terminal and start analyzing it._

## Theory

Reverse engineering is the process of analyzing a compiled program to understand what it does without access to its original source code. When software ships, human-readable code is compiled down into machine instructions, and reverse engineers work backwards from those instructions to recover intent, logic, and hidden data.

It shows up constantly in real-world scenarios:

- Malware analysts use it to work out what a sample actually does.
- Vulnerability researchers use it to find bugs in software with no available source code.
- Security teams use it to audit third-party binaries they didn't write.

There are several reverse engineering techniques, and picking the right one for the situation is the true skill. Here are a few approaches you will explore in this room:


| **Approach**       | **What it means**                                        | **When to use it**                                                            |
| ------------------ | -------------------------------------------------------- | ----------------------------------------------------------------------------- |
| Simple Analysis    | Search for readable strings inside the binary.           | The data you want might be stored in plaintext.                               |
| Static Analysis    | Read the disassembly or decompiled pseudocode.           | Plain strings are absent, but the logic is readable without running anything. |
| Dynamic Analysis   | Run the binary and observe it live under a debugger.     | The logic is complex, but the result appears in memory at runtime.            |
| Symbolic Execution | Treat the program as a system of equations and solve it. | Too many interdependent constraints to trace by hand.                         |

## Supporting Tools

Before analyzing any unfamiliar binary, you can inspect it using a set of supporting tools. This will help you better identify the right reverse engineering tools to use.

There is a wide variety of useful supporting tools. Here are three you can use on almost any Linux distribution:

**File**

The `file` command inspects a file's magic bytes and reports back what it finds. It extends `xxd` by also displaying additional information about the file.

In the target machine, open a terminal, navigate to the `~/recovered_terminals` folder, and test it out on the `hive_terminal` file.

**File Properties**

```python
emp7749@HIVE-NODE-7749:~$ pwd
/home/emp7749

emp7749@HIVE-NODE-7749:~$ cd ./recovered_terminals/
emp7749@HIVE-NODE-7749:~/recovered_terminals$ pwd
/home/emp7749/recovered_terminals

emp7749@HIVE-NODE-7749:~/recovered_terminals$ file ./hive_terminal 
./hive_terminal: ELF 64-bit LSB pie executable, x86-64, version 1 (SYSV), 
dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2, 
BuildID[sha1]=2f972fcea000dde19b449129833854398c6516f8, for GNU/Linux 3.2.0, not stripped
```

For a compiled Linux program, you should see it identified as an ELF binary, along with its target architecture and whether it's dynamically or statically linked. This will help you pick the right family of tools.

**Xxd**

Magic bytes, or file signatures, are short, fixed sequences of bytes located at the beginning of a file that uniquely identify the file format or data type. They act as a fingerprint for the file type, and allow operating systems and software to recognize a file's true type quickly, regardless of its file extension.

Many tools can dump raw binary information. You can use `xxd` and look at the first bytes:

Magic Bytes

```python
emp7749@HIVE-NODE-7749:~/recovered_terminals$ xxd hive_terminal | head -n 1
00000000: 7f45 4c46 0201 0100 0000 0000 0000 0000  .ELF............
```

In this case, the file is an ELF (Executable and Linkable Format). For a full list of well-known signatures, you can look at [this(opens in new tab)](https://en.wikipedia.org/wiki/List_of_file_signatures) Wikipedia article.

**Checksec**

Another useful supporting tool is `checksec`. This will show you what security measures are built into a binary. Go ahead and run this as well against the `hive_terminal` binary.

Checksec Properties

```python
emp7749@HIVE-NODE-7749:~/recovered_terminals$ checksec --file=hive_terminal --format=json | jq
{
  "hive_terminal": {
    "relro": "full",
    "canary": "yes",
    "nx": "yes",
    "pie": "yes",
    "rpath": "no",
    "runpath": "no",
    "symbols": "yes",
    "fortify_source": "yes",
    "fortified": "1",
    "fortify-able": "2"
  }
}
```

Checksec opens up a deep topic. For starters, here are the security features worth looking for:

- **Canary** - Detects stack buffer overflows before they're exploited.
- **NX** - Marks memory areas non-executable, blocking classic shellcode injection.
- **PIE** - Randomizes where the binary loads in memory on each run.
- **RELRO** - Restricts what the dynamic linker is allowed to overwrite after startup.

None of these gets in the way of solving this room. They matter far more when exploiting an executable, but this is a good habit to build early as a reverse engineer, too.

For example, you have to take into account whether PIE is enabled or not, as it will tell you if the program was compiled to run from any random memory address. If enabled, it is much harder to reliably target specific functions during exploits.

Lastly, it is worth knowing that `checksec` also works on different binaries, like PE (Windows OS) or Mach-O (macOS, iOS).

## Practical

The simplest question you can ask a binary is: "_What plaintext data do you have?_"

When a developer writes a string literal in C (e.g., a hardcoded message, a password, an error string), the compiler writes those bytes directly in the `.rodata` section, the binary's read-only data section, verbatim and in plain ASCII.

The tool for this is `strings`. It can scan a binary and show every sequence of printable characters above a minimum length (four, by default). Raising the minimum with the `-n` parameter cuts a lot of the noise. Go ahead and run this against the `hive_terminal`.

Strings Example

```python
emp7749@HIVE-NODE-7749:~/recovered_terminals$ strings ./hive_terminal
/lib64/ld-linux-x86-64.so.2
mgUa
fgets
stdin
puts
__stack_chk_fail
__printf_chk
[...]
```

You can extract a lot of useful information just by looking at a binary's strings. See if you can find the correct input to grant you access, as well as the flag for this task.