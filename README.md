# Image Lab Pro

An interactive **image and colour-processing playground** for Windows. Drop in an image, switch between colour spaces, tweak channels, brightness, contrast and quantisation in real time, inspect any pixel's colour, and watch the image's colours in a live 3D colour-space cloud.

Built with **.NET 10 WPF**, **SixLabors.ImageSharp**, **HelixToolkit.Wpf** (3D) and **CommunityToolkit.Mvvm**.

## Features

- **Import & export** — drag & drop or browse; save the result as PNG or JPEG
- **Image info** — file name, size and dimensions, plus a **pixel colour inspector**: click anywhere in the image to see a colour swatch, hex code and the value in RGB, HSV, YCbCr and CMYK
- **Colour spaces** — view the image in:
  - RGB, HSV, YCbCr, CMYK, CIELab, YUV, Grayscale
  - and an **Extract Red Channel** filter
- **Per-channel adjustments** — three sliders (0–2×) mapped to the active space: R/G/B, H/S/V, Y/Cb/Cr, C/M/Y, L/a/b or Y/U/V. Pixels are converted to that space, scaled and converted back to RGB live.
- **Brightness & Contrast** — real-time sliders from −1 to +1
- **Colour quantisation** — a levels slider (2–256) rounds every channel to that many levels
- **3D colour-space cloud** — an interactive HelixToolkit 3D scatter plot of the image's pixels in the selected colour space, each point drawn in its own colour (pixels are sampled for speed); orbit, zoom and pan to explore
- **Reset** — returns to the original image and RGB view

## Getting started

Requirements: Windows 10/11 and the **.NET 10 SDK**.

```bash
git clone https://github.com/Yamanboustati/image-color-lab.git
cd image-color-lab
dotnet run
```

Or open `ImageLabProject.csproj` in Visual Studio 2022+ / JetBrains Rider and run it.

Workflow: drop an image → choose a colour space (e.g. **HSV SHIFT**, **CIELab**, **Grayscale**) → drag the channel, brightness, contrast or quantisation sliders → click pixels to read their colours → **Save** the edited image.

## How it works

| File | Role |
|---|---|
| `ColorConverter.cs` | `ColorSpace` enum and conversion functions: RGB ↔ YUV, YCbCr, HSV, CMYK, CIELab |
| `ImageProcessor.cs` | Applies a colour space view to an `Image<Rgb24>`, per-pixel channel transforms, uniform colour quantisation and conversion to a WPF `BitmapSource` |
| `CloudVisualizer.cs` | Builds the HelixToolkit `Viewport3D` point cloud for the current colour space |
| `MainWindow.xaml` / `.xaml.cs` | UI, drag & drop, slider handlers (debounced/cancellable background work), pixel picker and save/import |
| `App.xaml` | Application resources and theme |

Adjustments are computed on background tasks with cancellation, so the UI stays responsive while dragging sliders on large images.

## Project structure

```text
ImageLabProject.csproj
MainWindow.xaml / .xaml.cs
App.xaml / App.xaml.cs
ColorConverter.cs        colour-space conversions
ImageProcessor.cs        image transformations and quantisation
CloudVisualizer.cs       3D colour-cloud renderer
```
