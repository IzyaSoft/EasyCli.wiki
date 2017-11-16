However, project is developing with Eclipse and VS(2013) with generating target as shared library, I think that it is better to add them as a source, but it is quite easy to link EasyCli as shared library (see VS project example, or Eclipse Tests Project). Also library could be build via classic makefile in Linux.

In VS projects it is possible to use library as NuGet package:

https://www.nuget.org/packages/EasyCli/

**General info and code example.**

Always when application is running from console we are placing arguments like in these examples

Windows:

> someapp.exe /somekey1 /someley2=somevalue2

Linux:

> $ someapp --somekeyLong -s --someKeyWithValue=SomeValue

The main entity which manage arguments parsing is CliManager.
It has options that sets:

1. Style of keys (Linux - and -- or Windows /)

2. What is using as separator in pairs key=value

3. Validator which ensures that arguments are correct (Validator could be overriden) 

4. Arguments: argc (number of options) and argv (array of C strings)

`CliManager(EasySoft::Cli::ICliValidator* validator, int argc, char** argv,
                                  bool linuxStyle = true, bool useSpaces = true, bool interactiveMode = false)`

There are some nested options that are often used in most application like (help, version, verbose e.t.c.) see DefaultKeys.h (help key defenition as -h or --help and verbose key definition -v or --verbose)

The heart of this library is parser (CliParser) which defines how is C-string contains only a key or pair key-value and are the in valid format or not. After parser completes his job the manager pass parsed data to validator. Default validator checks that args are correct: maybe app was started without args (if such option was switched on or it could print help (not in the default validator).

Minimal example is here:https://github.com/IzyaSoft/EasyCli/wiki/Full-usage-example

Parsed value could be accessed via series of methods (TryGetValue, TryGetInt or TryGetDouble) by argument key (key without symbols -, -- and \).

