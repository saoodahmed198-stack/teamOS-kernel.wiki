# teamOS v1.8 Command Reference

This page documents the current functional software suite built directly into the teamOS v1.8 command shell parser.


| Command | Category | Description |
| :--- | :--- | :--- |
| `help` / `cmds` | System | Displays the core list of functional kernel commands. |
| `help2` | System | Opens secondary documentation and advanced utilities. |
| `cpu` | Hardware | Executes a raw x86 `CPUID` instruction to query and print the processor vendor (e.g., `GenuineIntel`). |
| `mem` | Hardware | Queries the BIOS Data Area to print lower conventional memory bounds (typically reads `639 KB`). |
| `color` / `theme` | UI | Modifies the VGA attribute bytes to cycle terminal text and background colors instantly (defaults to Matrix Green!). |
| `paint` | App | Launches the text-mode typewriter canvas. Type letters to stamp shapes; use **Space** to overwrite and erase pixels. Press **Esc** to exit. |
| `calc` | App | Launches the large-number math engine supporting multi-digit addition routines. |
| `files` | Storage | Lists all available notes currently allocated in the system ramdisk environment. |
| `make note` | Storage | Creates a new text file configuration directly within the kernel buffer. |
| `read` / `cat` | Storage | Reads and outputs raw file contents directly onto the active shell screen. |
| `shutdown` | Power | Triggers an assembly processor halt line (`cli` / `hlt`) and flashes the retro "Safe to shut down" alert. |
