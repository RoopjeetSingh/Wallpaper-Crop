<h1 align="center">Wallpaper Crop</h1>

<p align="center">
  <strong>A lightweight manual cropper for turning wide movie stills into wallpapers.</strong>
</p>

<p align="center">
  <a href="./LICENSE"><img alt="license" src="https://img.shields.io/badge/license-MIT-blue.svg"></a>
</p>

Wallpaper Crop opens images one by one and crops each to a chosen aspect ratio. The height does not change but the width is cut based on the given aspect ratio. It was made so that I could convert movie screenshots into laptop wallpapers.

## How it works

* Each image is shown full-frame.
* A click near the left edge becomes the left border, when there is not enough room to place the crop to the left of that point.
* A click near the right edge becomes the right border, when there is not enough room to place the crop to the right of that point.
* If the click can sit in the middle, or cannot be either edge, it is the center of the crop.
* The box is drawn over the image. Clicking Enter crops and saves the cropped image and loads the next image.

## Features

- [x] One image at a time, with a red `x/y` counter at the top left displaying the number of images cropped / total images
- [x] Crops the excess dimension to match the requested aspect ratio
- [x] Click to align the crop to an edge or center it
- [x] Clicking Enter without using your mouse previews a centered crop, clicking enter again crops and saves the cropped image
- [x] Esc clears the box so that you can crop again
- [x] X permanently deletes the source image and skips to the next image
- [x] Right arrow postpones an image until the end
- [x] Left arrow revisits the previously viewed image, including postponed images; saving overwrites any existing crop
- [x] Already cropped images are skipped on the next run of the same folder
- [x] User is asked for the Aspect ratio, source folder, and output folder but you can keep the default values

## Install

Requires Python 3.

```bash
pip3 install Pillow
```

## Usage

```bash
python3 crop_tool.py
```

Press Enter at each prompt to keep the default.

| Prompt | Default | Description |
| --- | --- | --- |
| Aspect ratio | `16:10` | Width:height. Other examples: `16:9`, `21:9` |
| Source folder | `source_images` | Images to crop |
| Output folder | `cropped` | Where cropped files are saved |

If the output folder already has a file with the same name as a source image, that image is not shown. If you had 100 images to crop, had to go somewhere after the 60th image, and then came back and reran the tool, it would start from the 61st image.

### Controls

| Key | Action |
| --- | --- |
| Click | Place the crop. For a width crop, left/right align the respective border and middle centers it. For a height crop, top/bottom align the respective border and middle centers it |
| Enter | With no box, show a centered crop. With a box, save and open the next image |
| Esc | Clear the box |
| X | Permanently delete the current source image and skip to the next image, keeping any existing crop |
| Right arrow | Postpone the current image to the end. The counter does not advance. After going back, it moves forward again |
| Left arrow | Show the previously viewed image, including images postponed with Right; deleted images are excluded |

The red counter is `x/y`: the current crop position and the total number of images. Pending images use the number of saved crops plus one; revisiting a saved crop shows its saved position. Postponing does not increase progress. Pressing X reduces `y` by one after a successful deletion. Failed deletions leave the counter unchanged.

Left follows viewing order, not just saved crops. Right moves forward through that history until you return to the current pending image; it then postpones images as usual. Saving a postponed image while going back removes it from the pending queue, so it will not be offered again at the end. Revisiting or resaving an image does not count it twice. Viewing history is kept only for the current session and stores file paths, not loaded images.

Pressing X deletes the source file immediately, without confirmation or moving it to the Trash. Deleted images do not return at the end, when going back, or on later runs. Existing crops are kept if you delete while recropping. If deletion fails, an error is shown and the current image stays open.

Older entries in `.skipped-images.json` inside the output folder are still respected, but their source files are not deleted automatically. Remove an entry to make that image eligible again; images with existing crops will still be skipped as before. New deletions do not need entries in this file.

## Results

Sample stills from *Spider-Man: Across the Spider-Verse*, cropped to 16:10. Sources are in `source_images`, crops in `cropped`. The stills are from [this collection of 4K screenshots](https://www.reddit.com/r/IntoTheSpiderverse/comments/15t18ri/i_took_over_8000_4k_screenshots_of_across_the/).

| Original | Cropped |
| --- | --- |
| <img alt="Original still" width="420" src="https://github.com/RoopjeetSingh/Wallpaper-Crop/blob/de03538b6daef46b1b8d9ac789cc43860df7747b/source_images/Spider-Verse-1.jpg"> | <img alt="Cropped still" width="420" src="https://github.com/RoopjeetSingh/Wallpaper-Crop/blob/de03538b6daef46b1b8d9ac789cc43860df7747b/cropped/Spider-Verse-1.jpg"> |
| <img alt="Original still" width="420" src="https://github.com/RoopjeetSingh/Wallpaper-Crop/blob/de03538b6daef46b1b8d9ac789cc43860df7747b/source_images/Spider-Verse-2.jpg"> | <img alt="Cropped still" width="420" src="https://github.com/RoopjeetSingh/Wallpaper-Crop/blob/de03538b6daef46b1b8d9ac789cc43860df7747b/cropped/Spider-Verse-2.jpg"> |
| <img alt="Original still" width="420" src="https://github.com/RoopjeetSingh/Wallpaper-Crop/blob/de03538b6daef46b1b8d9ac789cc43860df7747b/source_images/Spider-Verse-3.jpg"> | <img alt="Cropped still" width="420" src="https://github.com/RoopjeetSingh/Wallpaper-Crop/blob/de03538b6daef46b1b8d9ac789cc43860df7747b/cropped/Spider-Verse-3.jpg"> |

## Demo

https://github.com/user-attachments/assets/09ddfe65-2148-49bf-b36f-6c4127ebc16b

Demo video

## Background

I had around 100 movie stills and wanted them as wallpapers. I tried to find tools that can help crop all my stills. I had around 100 images and I didn't want to waste a bunch of time. 

One tool I found was https://github.com/esimov/caire. The tool removes the least important parts of the image. While this is a great tool for some other purpose, it was horrible for a wallpaper since the image looked so distorted.

So I quickly built Wallpaper Crop. Most movie shots are already centered, so Enter is often enough to speedrun through all the cropped images. The 100 stills only took about a minute to crop.

## Author

Roopjeet Singh

## License

Copyright © 2026 Roopjeet Singh

This project is under the MIT License. See the [LICENSE](./LICENSE) file for the full license text.
