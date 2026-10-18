
```bat
cd /d D:\wk\WebKit

set "VS=D:\Program Files\Microsoft Visual Studio\18\Enterprise"
call "%VS%\VC\Auxiliary\Build\vcvars64.bat"

set "PATH=D:\wk\WebKit\WebKitBuild\Release\tools\gperf\bin;%LOCALAPPDATA%\Programs\Python\Python311;C:\Ruby32-x64\bin;%VS%\VC\Tools\Llvm\x64\bin;%VS%\Common7\IDE\CommonExtensions\Microsoft\CMake\CMake\bin;%VS%\Common7\IDE\CommonExtensions\Microsoft\CMake\Ninja;C:\Program Files\Git\usr\bin;%PATH%"
set "PERLIO=:crlf"

cmake --build WebKitBuild\Release --parallel 4
```

This uses the existing CMake configuration and builds incrementally with four parallel jobs.

## Run MiniBrowser

From the same command prompt:

```bat
WebKitBuild\Release\bin\MiniBrowser.exe
```

## Fresh setup

See the [official WebKit Windows build instructions](https://docs.webkit.org/Ports/WindowsPort.html).
