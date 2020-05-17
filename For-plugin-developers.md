# ExMachina Java API

Brief document about using the Java API.

## Script references

A `ScriptRef` holds all the needed data to retrieve a script's source code.

### From the `scripts/` folder
Use this method to reference a script stored in the `scripts/` folder.

```java
 // Will return a reference to the script located in plugins/ExMachina/scripts/example/some_script.js
ScriptRef.fromPath("example/some_script")
```

### Inline script

Use this method to reference an "inlined" script.

```java
ScriptRef.inline("print(\"I'm an in-lined script!\")
```

### Creating your own ScriptRef

