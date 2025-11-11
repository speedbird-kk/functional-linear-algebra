### Simple editing

1. Make new `hello.hs` file. Navigate to directory with `cd "{path}"` in PowerShell.
2. Run `ghci`. Then `:load hello.hs`. Then `main` to run the program in the interactive REPL.
3. Edit the code, run `:reload` and `main` to test again.

### General

`ghc` compiles the program into an executable for release builds. `runghc` can be used to run in PowerShell but see [Simple editing](#simple-editing) for preferred method.

### Project structure

