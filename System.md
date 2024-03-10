# Dependency Graphs
## Batch file
![DependenciesBAT.png](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/System/DependenciesBAT.png)
### Explanation
* _.bat_ = Batchfile distributes into the path `.../vox/<language sound folder(s)>/sound` and it creates files into `.../<language code folder(s)>`
* _OGG_ = Those files extension is renamed to WAV
* _WAV_ = Those files are distributed into the folders `sound` and `wav`
* _tpa_ = Files created by `.bat`. They contain WeiDU code.


## Template
![DependenciesBAT.png](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20PCVI/System/DependencyTP2.png)

# Self-defined File Extensions
"_Self-defined file extensions_" means files that are not WeiDU-specific extensions.
## tpp
This file extension is used for files needed in the patch. This template/tool doesn't use this extension.
## tpa
This file extension is used for files calling WeiDU internal functions/actions/macros. This template/tool uses this extension.
## tph
Generally used as header files(e.g. like in C++). This file type is used in this template/tool for libraries.
# Self-defined Folders
## prorietary
This folder is used for callig warnings, errors and other useful checks. 
## Lib
This folder contains external WeiDU libraries.

# Filtered CHARSND.2da Tables
The following tables contain filtered sound sets, most of which are used in IEEE PCVI.

* [BG:EE (Baldur's Gate:Enhanced Edition)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/BGEE/charsnd2DA_SLOTS.pdf)
* [SoD (Siege of Dragonspear)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/SoD/charsnd2DA_SLOTS.pdf)
* [BG2:EE (Baldur's Gate 2:Enhanced Edition)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/BGEE2/charsnd2DA_SLOTS.pdf)
* [IWD:EE (Icewind Dale:Enhanced Edition)](https://github.com/Incrementis/Infinity-Engine-Modding-Wiki-Content-/blob/main/IEEE%20ASfPC/Tables/IWDEE/charsnd2DA_SLOTS.pdf)