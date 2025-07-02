# `shell.build` File - Shellbuilder Configuration

The `shell.build` file is the configuration file used by Shellbuilder, a build system based on Bash syntax. This file defines project metadata, build settings, and custom build logic.

## File Structure

### Required Fields (`*=needed`)

These fields must be defined in every `shell.build` file:

```bash
readonly PROJECT_NAME="Example"               # Project name (*)
readonly PROJECT_VERSION="1.0"               # Project version (*)
readonly PROJECT_TYPE="application"          # "application" or "library" (*)
readonly PROJECT_AUTHOR="You"                # Author name (*)
```

### Optional Fields

```bash
readonly PROJECT_DESCRIPTION="Example Project"  # Project description
```

### Array Definitions

```bash
readonly PROJECT_BUILDTYPES=("release" "debug")  # Supported build types
readonly PROJECT_FILES=(                         # Source files
  "src/main.shsource"
  "src/a.shsource"
)
readonly PROJECT_MAIN="${PROJECT_FILES[0]}"      # Main entry (required for applications)
```

### Tools Definition

```bash
PROJECT_TOOLS["test"]="tools/test_script.sh"     # Custom tools (Shellbuilder auto-creates the array)
```

## Build Functions

### `build()`

Contains the main build logic. Can use Shellbuilder built-in functions:

```bash
build() {
  # Build logic
  build_script                    # Shellbuilder built-in function
  run_tool "test"                 # Execute a registered tool
}
```

### `clean()`

Contains cleanup logic:

```bash
clean() {
  # Cleanup logic
  clean_script $1                 # Shellbuilder built-in function ($1 = build dir)
}
```

## Built-in Functions

- `build_script`: Processes and builds the project files
- `clean_script`: Cleans build artifacts
- `run_tool <tool_name>`: Executes a registered tool

## Notes

1. All configuration variables should be declared as `readonly`
2. Array declarations use standard Bash syntax
3. The `PROJECT_MAIN` must be defined for `application` type projects
4. Tools are registered in the `PROJECT_TOOLS` associative array

## Example File

See the `example/shell.build` file in the project for reference.