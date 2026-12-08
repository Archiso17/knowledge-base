# Production Bash Script Practices

Excellent question. Writing production-grade bash scripts involves adopting a set of practices that make them robust, predictable, and safe. The `set` built-in command is the foundation for this.

Here are the most important settings and practices to use.

### 1. The "Unofficial Bash Strict Mode"

This is the most crucial part. You should start almost every production script with this line:

```bash
set -euo pipefail
```

Let's break down what each part does:

*   **`set -e`** (or `set -o errexit`)
    *   **Action:** The script will exit immediately if any command fails (returns a non-zero exit status).
    *   **Why:** This prevents the script from continuing in an unpredictable state. Without it, a failed command could be ignored, leading to corrupted data or cascading errors later on. It's a fundamental safety net.

*   **`set -u`** (or `set -o nounset`)
    *   **Action:** The script will exit if you try to use an undeclared variable.
    *   **Why:** This catches typos in variable names. A simple typo could cause a command like `rm -rf /$UNDECLARED_VAR/` to become `rm -rf //`, which could have disastrous consequences.

*   **`set -o pipefail`**
    *   **Action:** Makes a pipeline's exit status the exit status of the rightmost command to fail, or zero if all commands in the pipeline succeed.
    *   **Why:** By default, a pipeline's exit status is that of the *last* command only. This can hide failures. For example, `cat /nonexistent/file | grep "error"` would succeed without `pipefail` because `grep` (the last command) succeeds, even though `cat` failed. `pipefail` ensures the entire pipeline fails if any part of it does.

### 2. Debugging with `set -x`

*   **`set -x`** (or `set -o xtrace`)
    *   **Action:** Prints each command to the terminal *before* it is executed, showing all variable expansions.
    *   **Why:** This is invaluable for debugging. You can see the exact flow of your script and what values your variables hold at each step. It's common to enable this via a command-line flag (e.g., `--debug`) or an environment variable. You can also turn it on and off for specific sections of your script with `set -x` and `set +x`.

### Other Essential Practices for Production Scripts

Beyond `set`, here are other non-negotiable rules for writing high-quality scripts:

*   **Use `#!/usr/bin/env bash`**: This is more portable than the hardcoded `#!/bin/bash`. It finds the `bash` interpreter in the user's `PATH`.

*   **Always Quote Your Variables**: Use double quotes around variable expansions (e.g., `"$my_var"`) to prevent the shell from splitting variables on spaces or interpreting special characters.
    *   **Bad:** `touch $filename` (Fails if `$filename` is "My New File")
    *   **Good:** `touch "$filename"`

*   **Use `...` for Tests**: Prefer the double-bracket `...` syntax over single brackets `[ ... ]` or `test`. It's more modern, powerful, and less error-prone (it prevents word splitting and pathname expansion).

*   **Use `local` for Variables in Functions**: To avoid polluting the global scope and creating hard-to-debug side effects, always declare variables inside functions with the `local` keyword.

*   **Structure with a `main` Function**: This prevents your code from running when the script is sourced by another script and makes the entry point clear.

### Production-Grade Script Template

Here is a template that puts all these practices together.

```bash
#!/usr/bin/env bash
# Production Bash Script Practices
#
# -e: Exit immediately if a command exits with a non-zero status.
# -u: Treat unset variables as an error when substituting.
# -o pipefail: The return value of a pipeline is the status of
#              the last command to exit with a non-zero status.
set -euo pipefail

# --- Function Definitions ---

# @description Prints a usage message and exits.
usage() {
  echo "Usage: $0 [-d] <input_file>" >&2
  echo "  -d: Enable debug mode (prints commands as they are executed)." >&2
  exit 1
}

# @description The main logic of the script.
main() {
  # Use local for variables to avoid polluting global scope
  local input_file=""

  # --- Argument Parsing ---
  while getopts ":d" opt; do
    case ${opt} in
      d)
        # Enable debug mode
        set -x
        ;;
      ?)
        echo "Invalid Option: -$OPTARG" >&2
        usage
        ;;
    esac
  done
  shift $((OPTIND -1)) # Shift off the options and optional --.

  # Check for required arguments
  if -eq 0; then
    echo "Error: Missing required <input_file> argument." >&2
    usage
  fi

  input_file="$1" # Always quote variable assignments

  # --- Script Logic ---
  echo "Processing file: '$input_file'"

  if ! grep "some_pattern" "$input_file"; then
    # Handle expected failures explicitly if -e is too strict
    echo "Warning: Pattern not found in '$input_file'." >&2
  fi

  echo "Script finished successfully."
}

# --- Script Execution ---
# Call the main function with all script arguments
main "$@"
```
