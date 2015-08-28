[DrMemory](http://drmemory.org/) is a tool for detecting memory and Windows API usage.

I've tried portable version 1.8.1RC1 (https://github.com/DynamoRIO/drmemory/wiki/Downloads) on Windows 7 32bit (it doesn't support Windows 10 and 64bit).

I ran it as: `..\drmemory\bin\drmemory.exe -- .\rel\SumatraPDF.exe ..\f1.pdf`.

It does seem to find problems, not sure if/how many false positives.