To get the Import Table for a Portable Executable you need to get three other objects first, the _Import Directory_, the _Import Lookup Table_ and the _Hint & Name Table_.

Example:

    ExecutableImage image = ExecutableImage.Get(@"C:\Windows\explorer.exe");
    ImportDirectory directory = ImportDirectory.Get(image);
    ImportAddressTables ilt = ImportAddressTables.Get(directory);
    ImportHintNameTable hnt = ImportHintNameTable.Get(directory);

These tables represent the raw import information within the executable, however they're somewhat clunky to use so instead once you have these you can then get an instance of `Imports`. `Imports` makes it far simpler to access the main import information. 

Example:

    Imports imports = Imports.Get(ilt,hnt);

Both `Imports` and `ImportLibrary` support `IEnumerable<T>` so you can easily iterate

You can then iterate the imported libraries and functions.

Example:

    foreach(ImportLibrary library in imports)
    {
        Console.WriteLine("Library: " + library.Name);

        foreach(ImportLibraryFunction func in library)
        {
            if (func.BindingType == ImportLibraryBindingType.Name)
            {
                ImportLibraryNamedFunction named_func = (ImportLibraryNamedFunction)func;

                Console.WriteLine("    " + named_func.Name);
            }
            else
            {
                ImportLibraryOrdinalFunction named_func = (ImportLibraryOrdinalFunction)func;

                Console.WriteLine("    #" + named_func.Ordinal);
            }
        }
    }
