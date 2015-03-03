To get all mangled function names, you can simple run 'objdump -d libminecraftpe.so | grep "_ZN"' in folder with libminecraftpe.so.

To automatically demangling, you can use http://creepworks.herokuapp.com/cpp/demangle.html, or other online tools. There you can find them all: https://github.com/MRandyPE/Addon-Functions/wiki/All-functions-(without-description)

Another way to find all of the functions is to use IDA which let's you decompile the libminecraftpe.so file with ease.