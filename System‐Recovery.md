# Fault Isolation and Protection

Unlike mainstream kernels that lock up permanently during an unexpected state crash, teamOS features dedicated sandboxed exception-trapping loops.

### The `crash` Command
Designed as a controlled kernel panic simulation tool. When executed, it isolates the exception, prevents an automated CPU triple-fault hardware reset, and maintains an active shell prompt allowing the user to type `restore` to safely refresh the terminal screen memory buffers.

### The `panic` Command
An intentional stability routine. It immediately dumps volatile string arrays, flashes `Demo panic only. System recovered.`, and returns the cursor cleanly back to the `TeamOS>` prompt line with zero data corruption.
