To get the Export Table for a Portable Executable you need to get several other tables first including the _Export Directory_, _Export Function Address Table_, _Export Name Address Table_ and the _Export Name Ordinal Table_.

Example:

    ExecutableImage image = ExecutableImage.Get(@"C:\Windows\explorer.exe");
    ExportDirectory directory = ExportDirectory.Get(image);
    ExportTable<uint> function_addresses = 
        ExportTable<uint>.GetFunctionAddressTable(directory);
    ExportTable<uint> name_addresses = ExportTable<uint>.GetNameAddressTable(directory);
    ExportTable<ushort> ordinals = ExportTable<ushort>.GetOrdinalTable(directory);

These tables represent the raw export information within the executable, however they're somewhat clunky to use so instead once you have these you can then get an instance of `Exports`. `Export` makes it far simpler to access the main export information. 

Example:

    Exports exports = Exports.Get(directy,function_addresses,name_addresses,ordinals);

`Exports` supports `IEnumerable<T>` so you can easily iterate the exported functions.

Example:

    foreach(Export export in exports)
    {
        Console.WriteLine("Entry Point: 0x" + export.EntryPoint.ToString("X8"));
        Console.WriteLine("Name: " + export.Name);
        Console.WriteLine("Ordinal: " + export.Ordinal);
        Console.WriteLine("Forward Name: " + export.ForwardName);
    }
