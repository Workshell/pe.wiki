To get the Import Table for a Portable Executable you need to get three other objects first, the _Import Directory_, the _Import Lookup Table_ and the _Hint & Name Table_.

For example:

    ExecutableImage image = ExecutableImage.Get(@"C:\Windows\explorer.exe");
    ImportDirectory directory = ImportDirectory.Get(image);
    ImportAddressTables ilt = ImportAddressTables.Get(directory);
    ImportHintNameTable hnt = ImportHintNameTable.Get(directory);

Once you have these you can then get an instance of `Imports` which will aggregate the data held in the above tables into something more easier to access, for example:

    Imports imports = Imports.Get(ilt,hnt);

You can then iterate the imported libraries and functions, for example:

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
