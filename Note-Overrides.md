# What is a note override?

Note overrides are note templates that appear when the user goes to the manual of a module that have one.

# Implementing note overrides

It's a pretty easy task to do 😄 
You only need to go to `src/CS/ModuleNotes/NoteOverrides.cs` and add a new dictionary entry to the dictionary you find there (called `BaseOverrides`) (Don't modify `UserOverrides`!) with the key being the name of the module and the value being the override (New line: `\n`)