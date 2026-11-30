# Lab 3.1 Report: Understanding Data as Tensors
**Student Name:** Sadhvi Singh  
**Course:** Machine Learning (Lab 3.1)

## Tensor Shape Summary & Dimension Explanation
In Machine Learning, real-world unstructured data is encoded as multidimensional NumPy arrays (tensors). Adding an axis captures a new structural property: 2D `(H, W)` captures spatial height and width, 3D `(H, W, C)` adds color channels, 4D `(T, H, W, C)` adds temporal frames for video, and prepending a batch axis `(N, ...)` groups multiple samples for parallel processing.

| Data Type | Tensor Shape | Dimensions | Meaning |
| :--- | :--- | :--- | :--- |
| One tabular record | `(features,)` | 1D | Single sample feature vector |
| Tabular dataset | `(samples, features)` | 2D | Rows = samples, Columns = features |
| Single grayscale image | `(height, width)` | 2D | Single-channel intensity grid (`0–255`) |
| Multiple grayscale images | `(images, height, width)` | 3D | Batch of 2D grayscale images |
| Single RGB image | `(height, width, channels)` | 3D | Color image with 3 channels (R, G, B) |
| Multiple RGB images | `(images, height, width, channels)` | 4D | Batch of color images |
| Single video | `(frames, height, width, channels)` | 4D | Time-ordered sequence of RGB frames |
| Multiple videos | `(videos, frames, height, width, channels)` | 5D | Batch of video sequences |

## Reflection Questions (Part L)
1. **Why is a grayscale image represented as a 2D tensor?**  
   Each pixel needs only one brightness intensity value (`0` for black to `255` for white) arranged across two spatial axes: height (rows) and width (columns).
2. **Why is an RGB image represented as a 3D tensor?**  
   Color images require three separate intensity grids—Red, Green, and Blue—stacked along a third channel axis, giving shape `(height, width, 3)`.
3. **Why is a video represented as a 4D tensor?**  
   A video is an ordered sequence of RGB frames over time, adding a temporal `frames` axis to the 3D RGB image shape: `(frames, height, width, channels)`.
4. **What happens when we flatten an image?**  
   All rows, columns, and channels are unrolled end-to-end into a single 1D vector of length `height × width × channels` (e.g., `(8, 8, 3)` becomes `(192,)`).
5. **Why can flattening be useful for classical ML?**  
   Classical algorithms (such as Logistic Regression, SVMs, and Random Forests) expect tabular 2D inputs of shape `(samples, features)`, where each sample is a flat 1D feature vector.
6. **Why can flattening be harmful for image understanding?**  
   Flattening destroys 2D spatial neighborhood relationships—pixels that were vertically adjacent in the image end up far apart in the 1D vector, making shape and edge detection difficult.
7. **Why are CNNs better suited for image data than simple flattened input?**  
   Convolutional Neural Networks (CNNs) slide local 2D filters directly across the `(height, width, channels)` tensor, preserving spatial locality and learning translation-invariant features like edges, textures, and shapes.
8. **What does the channel dimension mean in an RGB image?**  
   It separates the color components (index `0` = Red, `1` = Green, `2` = Blue) whose combined intensities produce the full-color pixel.
9. **What does the frame dimension mean in a video?**  
   It indexes sequential time steps (snapshots), allowing models to capture motion and temporal dynamics across consecutive images.
10. **How is tabular data different from image data?**  
    Tabular data consists of independent, heterogeneous columns (e.g., price, state, age) with no spatial ordering, whereas image pixels are homogeneous intensity values whose meaning depends heavily on their 2D spatial neighbors.
