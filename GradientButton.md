# GradientButton Usage Guide

`GradientButton` is a customizable SwiftUI component that allows you to create buttons with a gradient background, customizable title, and action handler.

<img src="https://github.com/tolunaykan/SwiftFast/blob/main/images/gradientButton.png" width="400" height="150" />

## Features

- **Title**: The text displayed on the button.
- **Background Color**: The button's background color, defaulting to black.
- **Action**: A closure executed when the button is tapped.

## Usage

To use `GradientButton`, initialize it with the desired parameters:

```swift
GradientButton(
    title: "Button Title",
    backgroundColor: .blue
) {
    // Action to perform when the button is tapped
    print("Button tapped")
}
