I'm working on replacing nmake-based build with Visual Studio solution generated with premake.

I dabbled with premake4 in the past but it doesn't support latest VS 2013/2015.

Premake5 (http://premake.github.io/download.html#v5) is in beta but it works (I use latest alpha4).

I try to replicate `nmake` as close as possible. I look at the log of compilation with `nmake` (https://gist.githubusercontent.com/kjk/4b1e96502b2ee86c742d/raw/970e149869c052e1854ac212d830fcf40a2b6c9a/sumatra_build_log.txt) I construct `premake5.lua` to generate solution with the same flags.

Once that's done, we could try to restructure the project.

## Running

Download premake5. I put it in bin. Run `bin\premake5 vs2015` or `bin\premake5 vs2013`.

Eventually generated `vs2013` and `vs2015` directories will be checked in so this step will only be necessary when updating `premake5.lua` file.

## Differences

`nmake` allows passing arbitrary flags that we can turn into different /D defines to change what exactly is built.
I don't think it's possible with solution files. Alternatives:
* define a new configuration (e.g. `MyRelease`) with desired flags in `premake5.lua`
* for things like `SVN_PRE_RELEASE_VER`, `build_config.h` file which is empty usually but can be changed by a build script to add `#define SVN_PRE_RELEASE_VER...` etc.
