However, project is developing with Eclipse and VS(2013) with generating target as shared library, I think that it is better to add them as a source, but it is quite easy to link EasyCmdLineLibrary as shared library (see VS project example - EasyCmdUsageExample).

In VS projects it is possible to use library as NuGet package:

https://www.nuget.org/packages/EasyCmdLineReader/

https://www.nuget.org/packages/EasyCmdLineReader.redist/

https://www.nuget.org/packages/EasyCmdLineReader.symbols/

**General info and code example.**

Always when application is running from console we are placing arguments like in these examples

Windows:

> someapp.exe /somekey1 /someley2=somevalue2

Linux:

> $ someapp --somekeyLong -s --someKeyWithValue=SomeValue

The main entity which manage arguments parsing is CommandLineOptionsManager.
It has options that sets:

1. Style of keys (Linux - and -- or Windows /)

2. What is using as separator in pairs key=value

3. Validator which ensures that arguments are correct (Validator could be overriden) 

4. Arguments: argc (number of options) and argv (array of C strings)

`CommandLineOptionsManager(EasySoftCmdLine::ICommandLineOptionValidator* validator, int argc, char** argv,
                                  bool linuxStyle = true, bool useSpaces = true, bool interactiveMode = false)`

There are some nested options that are often used in most application like (help, version, verbose e.t.c.) see NestedOptions.h

The heart of this library is parser (CommandLineOptionsParser) which defines how is C-string contains only a key or pair key-value and are the in valid format or not. After parser completes his job the manager pass parsed data to validator. Default validator checks that args are correct: maybe app was started without args (if such option was switched on or it could print help (not in the default validator).

Minimal example is:

`
    EasySoftCmdLine::CommandLineOptionsManager cmdOptionsManager(new EasySoftCmdLine::ICommandLineOptionValidator(), 
    argc, argv);

    std::string outValue;

    if(cmdOptionsManager.TryGetValue(HELP_LONG, outValue) || cmdOptionsManager.TryGetValue(HELP_SHORT, outValue))
    {
        std::cout << helpMessage << std::endl;
        return 0;
    }

    if(cmdOptionsManager.TryGetValue(VERSION_LONG, outValue) || cmdOptionsManager.TryGetValue(VERSION_SHORT, outValue))
    {
        std::cout << EasySoftCmdLine::emulatorVersion << std::endl;
        return 0;
    }

    if(cmdOptionsManager.TryGetValue(VERBOSE_LONG, outValue) || cmdOptionsManager.TryGetValue(VERBOSE_SHORT, outValue))
        verboseMode = true;`// global variable

Parsed value could be accessed via series of methods (GetString, GetInteger or GetDouble) by argument key (key without symbols -, -- and \).

