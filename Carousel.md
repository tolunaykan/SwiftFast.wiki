# Carousel Component Guide

`Carousel` is a SwiftUI component used to display a horizontal scrolling list of images with smooth automatic transitions.

<img src="https://github.com/tolunaykan/SwiftFast/blob/main/images/carousel.gif" width="400" height="250" />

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
