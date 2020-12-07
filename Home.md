
Welcome to the vimrc wiki!

https://github.com/VundleVim/Vundle.vim

https://vimawesome.com/

https://kldp.org/node/125263


For Windows

1. install [gvim](https://www.vim.org/download.php)
1. install [7zip](https://www.7-zip.org)
1. set an environement variable %HOME% to C:\Users\{your windows user directory}
1. git clone [this project](https://github.com/jeonghum/vimrc)
1. openup vimrc and run install.bat
1. run gvim and :PluginInstall

ctags

https://sourceforge.net/projects/ctags/

cscope

https://code.google.com/archive/p/cscope-win32/downloads

curl

https://curl.haxx.se/download.html

- %HOME% has to be defined
- PATH to ctags, curl have to be added
- cscope, sort, sym-link to mkcscope.bat, sym-link to mkctags.bat and sym-link to rmtags.bat have to be copied under any PATH (just put them together with ctags)
- sym-link to .vimrc, sym-link to .llvm.vimrc have to be created under %HOME%

sym-links can be created with 'mklink' command in the cmd(command prompt) as an administrator


Personal memo :
https://stackoverflow.com/questions/3713765/viewing-all-git-diffs-with-vimdiff

http://seungigi.blogspot.kr/2012/02/vimdiff.html

https://stackoverflow.com/questions/5288875/how-to-expand-collapse-a-diff-sections-in-vimdiff/5292629#5292629


vi.bat & vim.bat

> @echo off
> 
> start C:\\"Program Files (x86)"\Vim\vim81\vim.exe


git bash setting tip:
https://medium.com/@violetboralee/windows-%EC%82%AC%EC%9A%A9%EC%9E%90%EB%A5%BC-%EC%9C%84%ED%95%9C-git-bash-%EC%84%A4%EC%A0%95-ac50acb34c46
