File System Director Wiki
=========================

The **File System Director** is a software and framework designed to work closely with Unix file systems, allowing the end user to manage files easily and securely.

The steps that the system takes before applying the changes are:

* **Validate** the script file, no code is run until the whole script is compiled.
* **Sandbox run**, runs the script in a safe sandbox (default to the folder .sandbox, but can be changed), all the files used in the script are copied to this sandbox, making it a resemblance of your directories.
* **Apply sandbox**, takes the existing sandbox directory and applies it to the system.

Alternatively, there's another step which considers backup every files that will be copied to the system.

There are two ways in which you can use the system, the first is as the **end user**, the second is as a **framework**.

## End user usage

```
fsdir FILE [options]
```

Whereas options can be:

```
 -s SANDBOX, --sandbox SANDBOX
                        Change the default sandbox dir
 -a, --apply           Apply sandbox
 -d, --display         Display the sandbox tree
 -t, --test            Test the script
 -r, --run             Run the script
 -k, --keep            Keep the sandbox
 -b, --backup          Backup before run
```

There are some rules when passing arguments to the system, and some of them can mean implicitly declared options, so for ease of usage, next is a list of sample usages, from the most basic to complex.

### Examples:

#### Validate and run sandbox

```
fsdir FILE -tr
```

Since before running validation is always needed, the `test` option is implicitly true when `run` is present, so the above command is same as:

```
fsdir FILE -r
```

And since this is the common usage, you can execute it just as `fsdir FILE`

#### Validation only

Before running the sandbox you may want to know if your script is actually a valid script, in that case, run:

```
fsdir FILE -t
```

Which will test the file and validate it.

**Additionally**: you can check the directory tree of the sandbox directory by adding the option `-d`.

#### Apply sandbox

After the sandbox directory is created, you can apply it to the system. The common way is first running the above command, and then, with the created sandbox, apply it using:

```
fsdir -a
```

If you are confident that the sandbox will be what you expect, you can do all at once:

```
fsdir -ra
```

Which will run everything and apply immediately. Take note that the apply method will delete the sandbox, if in any case you want to keep it, add the option `-k`.