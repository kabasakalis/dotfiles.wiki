# COMPILING C++ ON WINDOWS WITH LINUX TOOLCHAIN 
## USING VIM AS A C++ LIGHTWEIGHT IDE AND THE LANGUAGE SERVER PROTOCOL 


### Overview
---
This is just a short guide with references to online resources on how to set up
a C++ Linux toolchain compilation and development environment on Windows (targeting Windows) using Vim as 
a lightweight IDE.

### Prerequisites
 ####  Install [MSYS2](https://sourceforge.net/projects/msys2/files/Base/x86_64/)
---

   Installing MSYS2 creates a unix-like dev environment on windows with  clang and gcc compilers plus related tools.
   Note, several clang tools are not included in the pre-installed libraries, you may need to install LLVM for windows,
   separately from MSYS2 just to get those clang tools and include them in your system's path.

   _Resources:_
 
*  [Johannes Peter Blog](http://blog.johannesmp.com/2015/09/01/installing-clang-on-windows-pt3/)
*  [MSYS2 website](http://www.msys2.org/)


 ####  Build and Install [CCLS Language Server Protocol Server for C++](https://github.com/MaskRay/ccls)
---
   C/C++/ObjC language server supporting cross references, hierarchies, completion and semantic highlighting.

  Code completion (with both signature help and snippets),
 definition/references, and other cross references,
 cross reference extensions: $ccls/call $ccls/inheritance $ccls/member $ccls/vars,
 formatting,
 hierarchies: call (caller/callee) hierarchy, inheritance (base/derived) hierarchy, member hierarchy,
 symbol rename,
 document symbols and approximate search of workspace symbol,
 hover information,
 diagnostics and code actions (clang FixIts),
 semantic highlighting and preprocessor skipped regions,
 semantic navigation: $ccls/navigate.

   _Resources:_
*  [Build ccls for Windows](https://github.com/MaskRay/ccls/wiki/Build#windows)
 Make sure that the final executable location is included in system path.
 
####  Install Vim for Windows: [Installers](https://github.com/vim/vim-win32-installer/releases)
---
####  Install  [Spacevim](https://github.com/SpaceVim/SpaceVim)
---
####  Install Vim Language Server Protocol client [coc.nvim](https://github.com/neoclide/coc.nvim)
---
I use coc.vim to provide vim with all other LSP IDE features (leaving only formatting and linting to ALE).
####  Asynchronous linting/fixing for Vim and Language Server Protocol (LSP) integration [ALE](https://github.com/w0rp/ale)
---
I use ALE for linting with [clang-tidy](http://clang.llvm.org/extra/clang-tidy/), and code formatting with [clang-format](https://clang.llvm.org/docs/ClangFormat.html) 
#### [My spacevim configuration for coc.vim, cpptaks(CMake), ALE](https://github.com/kabasakalis/dotfiles/tree/master/spacevim)
---
#### [A demo C++ / CMake project to test the setup](https://github.com/kabasakalis/cmake-sfml-template )
---

####  [CMake command line tasks to configure,build and run the projects](https://github.com/kabasakalis/cmake-sfml-template/tree/master/tasks)
---
Convenient vim key bindings for these tasks are configured in my [cpptaks.vim file](https://github.com/kabasakalis/dotfiles/blob/master/spacevim/plugin/cpptasks.vim)

----

Note that it's essential to have a `compile_commands.json` file in the root of your project for LSP features to work.
This file is produced as a byproduct of the cmake compilation with the help of a flag. See `tasks` folder in sfml-project. 
Library dependencies of your cpp projects can be installed in your MSYS environment with the help of the pacman package manager.

This is just a brief (but complete) outline of the setup, it's up to you to work out the details with the help 
of the linked resources.