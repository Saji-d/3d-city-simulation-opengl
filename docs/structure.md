# Project structure

```text
3d-city-simulation-opengl/
  src/main.cpp                 Single-file OpenGL/GLUT simulation
  Project/Simulation City.cbp  Code::Blocks project
  Screenshots/                 Raw screenshots of day, night, rain, snow and traffic lights
  docs/                        Images used by the README and these notes
  assets/                      Banner and divider used by the README
  README.md                    Overview, controls, architecture and build steps
  LICENSE                      MIT licence
```

The scene is drawn with orthographic projection (`glOrtho`) in immediate mode. Shared state variables control night mode, rain, snow, traffic light state and vehicle speed. GLUT timers update positions and rain or snow particles, then call `glutPostRedisplay` so `display()` redraws the scene.

For build steps see [build.md](build.md); for the key list see [controls.md](controls.md).
