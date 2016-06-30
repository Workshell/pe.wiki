## Basic Usage

To begin add a using reference to `Workshell.PE` library. You then get an instance of `ExecutableImage` either from a file or a `Stream`.

For example:

    ExecutableImage image = ExecutableImage.FromFile(@"C:\Windows\System32\kernel32.dll");
