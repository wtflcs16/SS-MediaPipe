# MediaPipe · Object detection on Android

**Kotlin · CameraX · MediaPipe · TensorFlow Lite · OpenCV**

A detection box can sit in the right place on a saved photo and drift away from the same object in a live preview. The difference comes from how the screen scales the frame. This Android project handles three input modes and draws detections over each one.

## Three inputs, one overlay

| Input | When results arrive | How the view presents them |
| --- | --- | --- |
| Photo | Once for the selected image | Fit the whole image and draw its boxes |
| Saved video | At sampled timestamps | Match the boxes to playback time |
| Live camera | As frames finish processing asynchronously | Fill the preview and update the overlay as results arrive |

## Why the scale matters

Consider a **1280 × 720** frame on a **360 × 360** view, aligned at the top left.

| Display mode | Scale | Displayed frame | Result |
| --- | --- | --- | --- |
| Fit | 360 ÷ 1280 | 360 × 202.5 | The full frame is visible, with space below |
| Fill | 360 ÷ 720 | 640 × 360 | The right side extends beyond the view |

A box starting 600 pixels from the left belongs at **169 pixels** in the fitted image and **300 pixels** in the filled preview, rounded to the nearest pixel. The overlay uses the input dimensions and display mode to make that conversion.

A practical check is to move an object toward the edge of the frame, then compare the live preview with a saved clip. This makes a scaling error easier to see.

---

This public case study describes display geometry and timing. The client application and model files are private.
