# INSTALL FOR WINDOWS

# Cmake stuff

In MSYS2 UCRT64:

    pacman -S mingw-w64-ucrt-x86_64-make;
    pacman -S mingw-w64-ucrt-x86_64-gdb;

## Optional
SDL_image submodule dav1d requires nasm. If we ever need it:

    pacman -S mingw-w64-x86_64-nasm