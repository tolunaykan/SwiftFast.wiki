# Carousel Component Guide

`Carousel` is a SwiftUI component used to display a horizontal scrolling list of images with smooth automatic transitions.

[![](https://github.com/tolunaykan/SwiftFast/blob/main/images/carousel.mov)](https://github.com/tolunaykan/SwiftFast/blob/main/images/carousel.mov)

## Features

- **Images**: Takes an array of image names to display.
- **Customizable Content**: Use a closure to define the appearance of each image.
- **Auto-Scroll**: Automatically scrolls through images at regular intervals.

---

## Usage

### Basic Usage Example

```swift
Carousel(
    images: ["image1", "image2", "image3"]
) { imageName in
    Image(imageName)
        .resizable()
        .scaledToFit()
}
.frame(height: 300)
