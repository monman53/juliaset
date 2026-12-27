# Julia Set

Explore **Julia sets** in your browser. Move the mouse to change the parameter *c* and see the fractal change in real time.

**<https://monman53.github.io/juliaset/>**

[![Julia set with spirals in blue, white and orange, below a row of controls](screenshot.png)](https://monman53.github.io/juliaset/)

The picture shows how fast each point *z* escapes when *z*² + *c* is repeated.

## Features

- Real-time rendering on the GPU with WebGL
- Zoom up to 50 times
- Adjustable iterations, color cycles and gamma
- Five colors of your choice
- Save the picture as PNG

## Usage

| | |
| --- | --- |
| Change *c* | Move the mouse, or drag with a finger |
| Pause and resume | Click |
| Zoom | Scroll |

## Development

There is no build step. Serve the folder and open it:

```sh
python3 -m http.server
```

Built with Vue and three.js, both included in this repository.

## License

[MIT](LICENSE)
