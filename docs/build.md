# Build notes

The project is a single C++ source file, `src/main.cpp`.

## Code::Blocks (Windows)

1. Open `Project/Simulation City.cbp`.
2. Confirm that `glut32` and `opengl32` are in the linker settings.
3. Build and run the project.

## MinGW command line

```bash
g++ src/main.cpp -o city -lfreeglut -lopengl32 -lglu32
```

If GLUT is installed under a different name, change `-lfreeglut` to match the library on your machine.

## Common problems

- **Missing `GL/glut.h`**: install FreeGLUT and add its include folder to the compiler search path.
- **Unresolved `glut*` symbols**: the GLUT library is not linked or the library name is wrong.
- **Window opens but nothing draws**: the program needs a desktop OpenGL context; set the window size to `1450 x 750` as in `main.cpp`.
