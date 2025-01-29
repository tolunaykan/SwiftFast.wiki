# ImagePicker Usage Guide

`ImagePicker` is a SwiftUI component that allows users to select multiple images from their photo library using `PHPickerViewController`. It provides customization options such as selection limits and a dismissal handler.

## Features

- **Image Selection**: Allows users to pick multiple images from their photo library.
- **Selection Limit**: Set a limit for the number of images that can be selected (default: 20).
- **Dismiss Handler**: Execute a closure when the picker is dismissed.

## Usage

To use `ImagePicker`, initialize it with the required parameters:

```swift
@State private var selectedImages: [UIImage] = []
@State private var showPicker = false

Button(action: {
    showPicker = true
}) {
    Text("Select Images")
}
.sheet(isPresented: $showPicker) {
    ImagePicker(
        selectedImages: $selectedImages,
        selectionLimit: 5
    )
}
```

### Parameters

- `selectedImages: Binding<[UIImage]>` – A binding to an array that stores selected images.
- `selectionLimit: Int` – The maximum number of images a user can select (default: 20).
- `onDismiss: (() -> Void)?` – An optional closure executed when the picker is dismissed.

## Example Preview

The following example demonstrates how `ImagePicker` can be used within a SwiftUI view:

```swift
struct ImagePicker_Previews: PreviewProvider {
    struct PreviewContainer: View {
        @State private var showPicker = false
        @State private var selectedImages: [UIImage] = []
        
        var body: some View {
            VStack {
                Button(action: {
                    showPicker = true
                }) {
                    VStack {
                        Image(systemName: "plus.app")
                            .resizable()
                            .scaledToFit()
                            .foregroundColor(.blue)
                            .frame(width: 70, height: 70)
                        if !selectedImages.isEmpty {
                            Text("\(selectedImages.count) Image(s) Selected")
                                .foregroundStyle(.blue)
                                .fontWeight(.bold)
                                .padding(.top, 10)
                        }
                    }
                }
                .sheet(isPresented: $showPicker) {
                    ImagePicker(
                        selectedImages: $selectedImages,
                        selectionLimit: 2
                    )
                }
            }
        }
    }
    
    static var previews: some View {
        PreviewContainer()
    }
}
```

