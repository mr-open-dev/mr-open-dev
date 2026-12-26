<p align="center">
  <img src="./assets/black-hole-code.svg" alt="Black hole accretion disk rebuilt entirely from colored Unicode block characters" width="100%" />
</p>

<p align="center"><sub>EVENT HORIZON · RENDERED IN CODE</sub></p>

# mr.__open.dev

I'm mr.__open.dev — a developer building in the open, with a weakness for dark interfaces, generative visuals, and source code that is allowed to be artwork.

The hero above is not a raster image. It is the supplied black-hole image rebuilt from Unicode block characters, with each glyph carrying its source color.

## Code as bio

```ts
const mrOpenDev = {
  alias: "mr.__open.dev",
  username: "mr-open-dev",
  focus: ["open-source tools", "creative coding", "developer experience"],
  currently: "turning pixels into code",
  contact: "GitHub"
};
```

## How the artwork was made

Built with the `ascii-art` skill, following the `github-profile-readme` skill's Visual Showcase + Code-as-Bio pairing: one hero, real prose, no widget pile.

- Cropped the supplied 800×1340 screenshot to the 800×450 artwork band, removing the gallery letterbox and UI chrome.
- Lightly enhanced contrast, saturation, and sharpness so the faintest accretion stream survives quantization.
- Converted it in block style with original color and Bayer dithering.
- Rendered the hero as SVG text: a 160×70 glyph grid, 6,956 colored `<tspan>` characters, zero raster pixels.
- Kept the plain-code version at `assets/black-hole.txt` and embedded it below.

<details>
<summary>View the same image as plain code (132 columns)</summary>

```text
                                                                   ░ ░░░░▒▒▒░░░░░▒▒▓▒▓▒▓▒▓▒▓▒▓▒▓▒▒▒▒▒▒▒▒▒▒▒▒▒▒░▒░░░▒▒▒▒▒░░ ░        
                                                          ░   ░ ░ ░░░▒▓▒▒░▒░▒▒▓▓▓▓▓▓▓▓▓▓▓▓█▓█▓█▓█▓█▓▓▓▓▓▓▒▓▒▓▒▓▒▓▒▒░░░▒▒▒▒▒░░ ░   ░ 
                                                               ░ ░░▒▒▒░░░▒▒▓▓▓▓▓▓▓▓█▓█████▓█▓█▓█▓█▓███▓███▓▓▓▓▒▓▒▓▒▓▒▒░░░▒░▒▒▒░░    
                                            ░   ░   ░   ░ ░ ░░░░▒▒▓▒▒░▒▒▓▓▓▓▓▓█████████▓█▓█▓█▓█▓█▓█▓█▓█▓███████▓▓▓▓▒▓▒▓▒▓▒▒░▒▒▒▒▒░░ 
                                                           ░ ░░▒▒▒░░░▒▒▓▒▓▓█▓███▓█▓█▓█▓█▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓█▓▓▓█▓█▓█▓█▓█▓▓▒▓▒▓▒▒░░░▒▒▒░░
                                          ░   ░   ░ ░ ░ ░ ░░░▒▓▒░░▒▒▓▒▓▓█████▓███▓█▓▓▓▓▒▓▒▒▒▒░▒░▒░▒▒▒▒▓▓▓▓█▓█▓█▓█▓█████▓▓▒▓▓▓▒▒░▒░▒▒
                                                         ░░▒▒▒░░░▒▒▒▒▓▓█▓█▓█▓█▓▓▓▓▒▒▒▒░░░░ ░ ░ ░░░ ░░░░░░▒▒▒▒▓▓█▓█▓█▓█▓█▓▓▒▓▓▓▒▒▒▒░▒
                                ░   ░   ░ ░ ░ ░ ░ ░ ░ ░ ░░▒▒▒░░▒▓▒▒▒███▓███▓█▓▓▒▒░░░░░░░░░░░░░░░░░░░░░░░░░░░▒░▒▒▓▓█▓███▓███▓▓▓▓▓▓▓▒▒
                                                   ░   ░░▒░▒░░▒▓▒▒▓█▓▓▓█▓█▓▓▒▒░░ ░ ░ ░ ░ ░ ░   ░   ░ ░ ░ ░░░ ░░░░▒▒▓▓█▓█▓█▓█▓▓▓▓▓▓▓▓
                                  ░   ░ ░ ░ ░ ░ ░ ░ ░ ░▒▒░▒░▒▒▓▒▓▓█▓█▓█▓▓▓▓▒▒░░░░░░░░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░░░░░░░░▒▒▒▓███▓███████▓█▓
                                             ░   ░ ░ ░░░░▒░▒▒▓▒▓▓█▓█▓█▓▓▒▓░░ ░░░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░░░ ░░▒▒▓▓█▓███▓█████
                            ░   ░ ░ ░ ░ ░ ░ ░ ░ ░ ░░▒░▒▒▒░▒▒▓▒▓▓█▓█▓█▓▓▓▓░░░░░░ ░░░ ░░░ ░░░ ░░░ ░░░ ░░░ ░░░ ░ ░ ░░░░░░▒▒▓▓█▓███▓█▓██
                                           ░   ░ ░ ░░░▒▒░▒▒▓▒▓▓█▓█▓█▓▓▒▒░░░░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░░░ ░░▒░▒▒▓▓█▓█▓███
                          ░   ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ▒░░▒▓░▒▒▓▓█████▓█▓▓▓▒░░░▒░░░░░░ ░░░ ░░░ ░░░ ░░░ ░ ░ ░ ░ ░ ░ ░ ░ ░░░░░░▒░▒▓█▓██████
                                     ░ ░ ░ ░ ░ ░░░░░▒▓░▒▒▓▓▓████▓█▓▓▒▒░░░▒ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░░▒ ░░░░▒▒█▓█████
                    ░   ░   ░ ░ ░ ░ ░ ░ ░ ░ ░░░░▒░▒▓▓░▒▓▓▓███████▓▓▓▒░░░▒░░░░░░░░░░░░░░░░░░░░░░ ░░░ ░░░ ░░░ ░░░ ░░░░░▒▓░░░░░▒▒██████
                                   ░   ░ ░ ░ ░░░░▒▒▒░▓▓▓▒▓██▓█▓█▓▓▓▓░░░░░░░░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░░▒▓▒▒▓▓▓▓█▓█████
                      ░   ░ ░ ░ ░ ░ ░ ░ ░ ░░░░▒▒▒▒▒▒▓▓▓▓████████▓▓▓▒▒░░░░░░░░░░░░░░░░░░░░░░░░░░░░ ░ ░ ░ ░ ░░░░░░▒▒▓▓█▓███████▓█▓█▓▓▓
                                 ░ ░ ░ ░ ░░▒▒▒▒▒▒▓▓▓▓▓▓███▓███▓▓▓▓▒▒░░░▒░░ ░░░ ░░░ ░░░ ░ ░ ░ ░ ░ ░ ░░▒▒▒▒▓▓▓▓█▓█████▓█▓▓▓▓▒▓▒▓▒▓▒▒▒▒
                    ░ ░ ░ ░ ░ ░ ░ ░ ░░░░▒▒▒▒▓▒▓▓█▓███████████▓▓▓█▒▒░░░░▒▒░░░░░░░░░░░░░░░░░░░▒▒▒▒▓▓█████████████▓▓▓▓▓▓▓▓▒▓▒▓▒▓▒▒░░░░ 
                               ░   ░ ░░▒▒▒▒▓▓▓▓█▓███████████▓▓██▓▓▒▒ ░░▓▒░ ░ ░░░░░░▒░▒▒▓▓▓▓███████▓█▓▓▓▓▒▓▒▓▒▓▒▓▒▓▒▒▒▒░░░░░▒▒▒░░ ░ ░
                      ░ ░ ░ ░ ░░░░▒▒▒▒▓▓▓▓█▓███████████████████▓▓▓▓░░░▒▓▓▒▓▒▓▓█▓███████████▓█▓▓▓▓▓▓▓▓▒▓▒▓▒▒▒▒░▒░▒░░░░ ░░░░▒▒▒░░░░ ░ 
                           ░░░░░░▒▒▒▒▓▓▓▓█▓███████████████████▓█▓█▓█▓█████████████▓█▓█▓▓▓▓▒▓▓▓▒▓▒▒▒▒░▒░░░░░░ ░ ░ ░ ░ ░ ░░▒░▓▒▒░░░░ ░
                ░   ░ ░ ░░▒▒▒░▒░▒▒▓▓█▓███████████████████████████████████▓▓▓▓▓▓▓▓▓▓▒▓▒▓▒▓▒▒▒▒░░░░░░░░░░ ░░░ ░░░ ░░░ ░░░░▒▒▓▓▓▒▒░▒░░ 
                 ░ ░ ░░▒░░░░░▒▒▒▒▓▓▓▓███████████████████▓█▓█▓▓▓▓▓▓▒▓▒▒▒▒░▒░▒░▒▒▒░▒░░░░░░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░░▒▒▓▓▓▒▒░▒░░ ░
          ░░░░░░░░░░░░▒▒▒▒▒▒▒▒▓▓▓████████████████▓█▓▓▓█▓▓▓▓▒▓▒▓▒▒░▒░▒▒▒░░░░░░░░░░ ░░░ ░░░ ░░░ ░░░ ░░░ ░ ░ ░ ░ ░ ░ ░ ░░▓▓█▓█▓▓▒▒▒▒░░ 
       ░░░░░░░░░░░ ░ ░░▒▒▒▒▓▒▓▓█▓▓▓█▓█▓▓▓▓▓▓▓▓▒▓▓▓▒▓▒▒▒▒▒▒░░░░░░░░░░░▓▒▒▒░ ░░░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░▒▓▓█▓█▓▓▒▒▒▒░░  
░ ░░░░░░░ ░ ░ ░░▒▒▒░▒▒▓▒▓▓▓▓▓▓▓▒▓▒▒▒▒▒▒▒▒▒▒▒▒▒▒░▒░░░░░░░░░░░░░░░░░░░▒▒▒▒▒▒▒░░░░░░░░░░░░ ░░░ ░░░ ░░░ ░░░ ░ ░ ░░░ ░░▒▒▓▓███▓▓▒▒▒▒░░ ░ 
 ░ ░ ░░░ ░░░░▒▒▒▒▒▒▒░▒░▒░▒░░░░░░░░░░ ░ ░░░░░ ░ ░ ░ ░ ░░░ ░░░ ░░░ ░░░░░░▓▓▓▓▓▒▒░░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░░▓▓▓▓█▓█▓▒▒▒░▒░░    
░ ░░░░░░░░░░▒░▒░░░░░░░░░░░░░░ ░ ░ ░ ░ ░ ░ ░░░ ░░░░░░░░░░░░░░░░░░░░░░▒░▒▒▓▓█▓█▓█▓▒░░░░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░░░░▒▓▓▓███▓▓▒▓▒▒▒▒░░░░ ░ 
 ░ ░ ░ ░ ░ ░ ░ ░ ░   ░   ░       ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░░░ ░░░ ░ ░ ░░▒░▒▒▒▒█▓█▓█▓█▓▓▒▒░░░░ ░ ░ ░ ░ ░ ░░░░▒░▒▒▓▓█▓█▓█▓▓▒▒▒▒▒▒░░      
░ ░ ░   ░               ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░░░ ░░░░░░░░░░░░░░░░░░░░░░▒▒▒▒▒▒▓▓███████▓▓▓▓▒▒▒▒▒▒░▒▒▒▒▒▒▓▒▓▓█▓█████▓▓▒▓▒▒░▒▒▒░░ ░ ░ ░ 
                                   ░   ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░░▒░▒░▒▒▒▒▓▓█▓█▓█▓█▓█▓█▓▓▓▓▓▓▓█▓█▓█▓█▓█▓█▓▓▒▓▒▒▒▒▒▒░░ ░        
                          ░   ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░░░ ░░░ ░░░ ░ ░ ░░░░▒▒▒▒▒▒▒▒▓▓█▓███████▓███████████▓█▓▓▒▓▒▒▒▒▒▒▒▒░░ ░ ░ ░   ░ 
                                     ░   ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░░▒░▒▒▒▒▒▒▒▒▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▒▓▒▒▒▒▒▒▒▒░▒▒▒░░              
                            ░   ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░ ░░░░▒▒▒▒▒▒▒▒▒▒▒▒▓▒▓▒▓▒▓▒▓▒▒▒▒▒▒▒▒▒▒▒▒░░ ░ ░ ░ ░ ░ ░ ░   
                                               ░   ░   ░   ░   ░   ░   ░   ░   ░ ░░▒░▒▒▒░▒░▒░▒░▒░▒░▒░▒░▒░▒▒▒░▒░░                    
```

Same source image, same block style — a narrower grid so the code stays legible in a terminal or markdown code block at any width.

</details>

## Contact

<p align="center">
  <a href="https://github.com/mr-open-dev"><img src="https://img.shields.io/badge/GitHub-mr--open--dev-0B0E13?style=flat-square&logo=github&logoColor=CFAB65" alt="GitHub profile mr-open-dev" /></a>
</p>

GitHub is home base: [github.com/mr-open-dev](https://github.com/mr-open-dev).

<p align="center"><sub>Pixels in. Code out. · mr.__open.dev</sub></p>
