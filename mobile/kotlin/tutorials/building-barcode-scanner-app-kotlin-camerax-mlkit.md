---
title: "Building a Barcode Scanner App with Kotlin, CameraX, and ML Kit"
description: "A hands-on tutorial on building a production-ready barcode scanner in Kotlin — binding CameraX Preview and ImageAnalysis use cases, feeding frames to ML Kit, handling rotation, debouncing duplicate reads, and releasing resources correctly."
category: "mobile"
technology: "kotlin"
difficulty: "intermediate"
type: "tutorial"
locale: "en"
---

# Building a Barcode Scanner App with Kotlin, CameraX, and ML Kit

## Summary

This tutorial builds a complete barcode and QR scanner for Android using CameraX for frame capture and ML Kit for on-device decoding. You will bind a preview and an analysis use case to a single lifecycle-aware camera session, convert YUV frames into ML Kit inputs with correct rotation, throttle the analyzer so that a single barcode is not reported forty times per second, and publish results to Compose UI through a `StateFlow`. The finished feature scans product codes and QR payloads without any network round trip.

## Target Audience

- Android developers who are comfortable with Compose, coroutines, and Gradle but have never wired a camera pipeline.
- Intermediate level. You should already know how to build and run a multi-screen Compose app.

## Prerequisites

- Android Studio with the Android SDK for API 21+ and a physical device. Emulators ship a synthetic camera that is adequate for layout work but unreliable for real decoding.
- Kotlin 2.x with the Compose compiler plugin, and a project already using Jetpack Compose.
- Permission handling basics (`ActivityResultContracts.RequestPermission`).
- Familiarity with `StateFlow`, `viewModelScope`, and `LaunchedEffect`.

## Learning Objectives

By the end of this tutorial, you will be able to:

- Add CameraX and ML Kit dependencies and explain the difference between the bundled and unbundled barcode models.
- Bind `Preview` and `ImageAnalysis` use cases to a single `ProcessCameraProvider` session tied to the lifecycle owner.
- Convert `ImageProxy` frames into an `InputImage` with the correct rotation and format metadata.
- Debounce repeated detections and suppress duplicate scans without dropping legitimate re-scans.
- Release the analyzer and camera resources so that the scanner survives configuration changes and background/foreground transitions.

## Context and Motivation

Barcode scanning looks like a solved problem until it ships. The naive version — start a camera, run detection on every frame, show the first result — fails in three predictable ways. Frame analysis runs on a background executor while the preview runs on the UI thread, so a slow analyzer silently drops frames or blocks the preview. Rotation metadata is frequently ignored, which makes detection work in portrait and fail in landscape. And a successful decode repeats on every subsequent frame, so a single scan fires the "product found" navigation dozens of times.

Warehouse inventory, point-of-sale, ticketing, and logistics apps all depend on this feature behaving predictably in poor lighting and at odd angles. The difference between a demo and a shippable scanner is almost entirely resource management and result throttling, not the decoding call itself.

## Core Content

### CameraX versus Camera2

`Camera2` exposes the full camera HAL and expects you to manage sessions, surfaces, capture requests, and device state yourself. That is several hundred lines before you see a preview. CameraX is a Jetpack library built on top of Camera2 that provides three high-level use cases:

- `Preview` renders the viewfinder into a `PreviewView`.
- `ImageAnalysis` delivers frames to your code for processing.
- `ImageCapture` handles still photos, which this tutorial does not need.

CameraX resolves device differences internally, including the front/back camera selection, resolution negotiation, and rotation, which is why it is the right choice for a scanner. You still own two things: the analyzer's execution policy and the frame-to-model conversion.

### Bundled versus unbundled ML Kit models

ML Kit ships barcode scanning in two flavors:

- The bundled model (`com.google.mlkit:barcode-scanning`) is compiled into your APK. It works offline on first launch and adds a few megabytes to the download.
- The unbundled model (`com.google.android.gms:play-services-mlkit-barcode-scanning`) is delivered through Google Play services. The APK stays small, but the first scan on a device may wait for the model to download, and devices without Play services cannot scan at all.

Choose bundled when scanning is a core feature in a retail, warehouse, or field app. Choose unbundled when barcode scanning is incidental and APK size is a hard constraint.

### The scanning pipeline

The pipeline has four stages, and each stage has a failure mode worth designing around:

```text
CameraX ImageAnalysis frame (YUV_420_888)
        |
        v
ImageProxy -> InputImage.fromMediaImage(image, rotationDegrees)
        |
        v
ML Kit BarcodeScanner.process() on a background executor
        |
        v
MutableStateFlow<ScanState> -> Compose UI (scan result / duplicate ignored)
```

The image proxy must be closed after processing or the camera stalls after roughly a dozen frames — this is the single most common bug in scanner code. ML Kit's `process()` returns a `Task`, so the close has to happen in both success and failure paths.

### Choosing an analysis strategy

`STRATEGY_KEEP_ONLY_LATEST` keeps exactly one pending frame and discards older ones. For scanning, this is almost always correct: a stale frame is worthless, and processing every frame would back up the queue. `STRATEGY_BLOCK_PRODUCER` is for cases where every frame matters, such as video recording, and will throttle the camera if the analyzer is slow.

Pair the strategy with a resolution target. ML Kit does not need 4K frames to read a 30 mm barcode; `ResolutionSelector` at 1280x720 is both faster and more reliable at close range than the sensor's maximum.

### Rotation and coordinate mapping

`InputImage.fromMediaImage()` requires the frame's rotation relative to the device's natural orientation. CameraX reports it as `imageProxy.imageInfo.rotationDegrees`, which already accounts for display rotation and front-camera mirroring. Passing `0` hard-coded is the reason many scanners work in portrait and silently fail in landscape.

If you draw an overlay box on top of the preview, remember that the overlay lives in view coordinates while barcode corners arrive in image coordinates. Scale by the ratio of the viewport to the analysis resolution, and rotate by the same degrees.

### Debouncing and duplicate suppression

Detections repeat every frame while the code stays in view. Filter in two layers:

- Normalize and reject empty values at the analyzer boundary, then emit only when the payload differs from the last emitted payload.
- Add a cooldown window (roughly 1.5 to 2 seconds) so that the same product rescanned intentionally is still accepted after the user moves away and returns.

The cooldown belongs in the ViewModel, not in the analyzer. The analyzer should stay a pure frame-to-result translator so it remains testable and does not hold state across camera restarts.

## Code Examples

### Dependencies

```kotlin
// app/build.gradle.kts
dependencies {
    val cameraxVersion = "1.4.1"
    implementation("androidx.camera:camera-core:$cameraxVersion")
    implementation("androidx.camera:camera-camera2:$cameraxVersion")
    implementation("androidx.camera:camera-lifecycle:$cameraxVersion")
    implementation("androidx.camera:camera-view:$cameraxVersion")

    // Bundled model: offline, adds a few MB to the APK.
    implementation("com.google.mlkit:barcode-scanning:17.3.0")

    implementation("org.jetbrains.kotlinx:kotlinx-coroutines-android:1.9.0")
}
```

Declare the camera permission in the manifest. The feature is not a hard requirement, so mark it as such for Play Store filtering:

```xml
<uses-feature android:name="android.hardware.camera.any" android:required="false" />
<uses-permission android:name="android.permission.CAMERA" />
```

### The frame analyzer

```kotlin
package com.example.scanner.camera

import androidx.camera.core.ImageAnalysis
import androidx.camera.core.ImageProxy
import com.google.mlkit.vision.barcode.BarcodeScanner
import com.google.mlkit.vision.barcode.BarcodeScannerOptions
import com.google.mlkit.vision.barcode.BarcodeScanning
import com.google.mlkit.vision.barcode.common.Barcode
import com.google.mlkit.vision.common.InputImage

class BarcodeAnalyzer(
    private val onResult: (String) -> Unit,
    private val onFailure: (Throwable) -> Unit = {},
) : ImageAnalysis.Analyzer {

    // Restrict formats: every extra format costs a little latency per frame.
    private val scanner: BarcodeScanner = BarcodeScanning.getClient(
        BarcodeScannerOptions.Builder()
            .setBarcodeFormats(
                Barcode.FORMAT_EAN_13,
                Barcode.FORMAT_EAN_8,
                Barcode.FORMAT_UPC_A,
                Barcode.FORMAT_CODE_128,
                Barcode.FORMAT_QR_CODE,
            )
            .build()
    )

    override fun analyze(imageProxy: ImageProxy) {
        val mediaImage = imageProxy.image ?: run {
            imageProxy.close()
            return
        }

        val input = InputImage.fromMediaImage(mediaImage, imageProxy.imageInfo.rotationDegrees)

        scanner.process(input)
            .addOnSuccessListener { barcodes ->
                barcodes.firstNotNullOfOrNull { it.rawValue }?.let(onResult)
            }
            .addOnFailureListener(onFailure)
            .addOnCompleteListener {
                // Always close, whatever the outcome. Skipping this stalls the camera.
                imageProxy.close()
            }
    }

    fun shutdown() {
        scanner.close()
    }
}
```

### Binding the use cases

```kotlin
package com.example.scanner.camera

import android.content.Context
import androidx.camera.core.CameraSelector
import androidx.camera.core.ImageAnalysis
import androidx.camera.core.Preview
import androidx.camera.core.resolutionselector.ResolutionSelector
import androidx.camera.core.resolutionselector.ResolutionStrategy
import androidx.camera.lifecycle.ProcessCameraProvider
import androidx.camera.view.PreviewView
import androidx.core.content.ContextCompat
import androidx.lifecycle.LifecycleOwner
import java.util.concurrent.Executors

class CameraController(context: Context) {

    private val executor = Executors.newSingleThreadExecutor()
    private var analyzer: BarcodeAnalyzer? = null
    private var provider: ProcessCameraProvider? = null

    fun start(
        lifecycleOwner: LifecycleOwner,
        previewView: PreviewView,
        onBarcode: (String) -> Unit,
    ) {
        val providerFuture = ProcessCameraProvider.getInstance(previewView.context)

        providerFuture.addListener({
            val cameraProvider = providerFuture.get()
            provider = cameraProvider

            val preview = Preview.Builder()
                .build()
                .also { it.surfaceProvider = previewView.surfaceProvider }

            val analysis = ImageAnalysis.Builder()
                .setResolutionSelector(
                    ResolutionSelector.Builder()
                        .setResolutionStrategy(
                            ResolutionStrategy(
                                android.util.Size(1280, 720),
                                ResolutionStrategy.FALLBACK_RULE_CLOSEST_HIGHER_THEN_LOWER,
                            )
                        )
                        .build()
                )
                .setBackpressureStrategy(ImageAnalysis.STRATEGY_KEEP_ONLY_LATEST)
                .build()

            val localAnalyzer = BarcodeAnalyzer(onResult = onBarcode)
            analyzer = localAnalyzer
            analysis.setAnalyzer(executor, localAnalyzer)

            cameraProvider.unbindAll()
            cameraProvider.bindToLifecycle(
                lifecycleOwner,
                CameraSelector.DEFAULT_BACK_CAMERA,
                preview,
                analysis,
            )
        }, ContextCompat.getMainExecutor(previewView.context))
    }

    fun stop() {
        provider?.unbindAll()
        provider = null
        analyzer?.shutdown()
        analyzer = null
        executor.shutdown()
    }
}
```

Binding the analysis use case to the lifecycle owner is what makes backgrounding the app tear the camera down and bringing it back rebind automatically.

### ViewModel with duplicate suppression

```kotlin
package com.example.scanner.ui

import androidx.lifecycle.ViewModel
import androidx.lifecycle.viewModelScope
import kotlinx.coroutines.flow.MutableStateFlow
import kotlinx.coroutines.flow.StateFlow
import kotlinx.coroutines.flow.asStateFlow
import kotlinx.coroutines.launch

sealed interface ScanState {
    data object Idle : ScanState
    data class Detected(val code: String) : ScanState
    data class Error(val message: String) : ScanState
}

class ScannerViewModel : ViewModel() {

    private val _state = MutableStateFlow<ScanState>(ScanState.Idle)
    val state: StateFlow<ScanState> = _state.asStateFlow()

    private var lastCode: String? = null
    private var lastSeenAt: Long = 0L
    private val cooldownMs = 1_800L

    fun onBarcode(raw: String) {
        val code = raw.trim()
        if (code.isEmpty()) return

        val now = System.currentTimeMillis()
        val isRepeat = code == lastCode && now - lastSeenAt < cooldownMs
        lastCode = code
        lastSeenAt = now
        if (isRepeat) return

        _state.value = ScanState.Detected(code)
    }

    fun onAnalyzerFailure(error: Throwable) {
        _state.value = ScanState.Error(error.message ?: "Scan failed")
    }

    fun reset() {
        lastCode = null
        lastSeenAt = 0L
        _state.value = ScanState.Idle
    }
}
```

### Composable screen

```kotlin
@Composable
fun ScannerScreen(
    viewModel: ScannerViewModel = viewModel(),
    onCodeScanned: (String) -> Unit,
) {
    val state by viewModel.state.collectAsStateWithLifecycle()
    val context = LocalContext.current
    val lifecycleOwner = LocalLifecycleOwner.current

    val cameraController = remember { CameraController(context) }
    var hasPermission by remember {
        mutableStateOf(
            ContextCompat.checkSelfPermission(context, Manifest.permission.CAMERA) ==
                PackageManager.PERMISSION_GRANTED
        )
    }
    val permissionLauncher = rememberLauncherForActivityResult(
        ActivityResultContracts.RequestPermission()
    ) { granted -> hasPermission = granted }

    LaunchedEffect(hasPermission) {
        if (!hasPermission) permissionLauncher.launch(Manifest.permission.CAMERA)
    }

    Box(Modifier.fillMaxSize()) {
        if (hasPermission) {
            AndroidView(
                factory = { ctx ->
                    PreviewView(ctx).also { previewView ->
                        cameraController.start(lifecycleOwner, previewView, viewModel::onBarcode)
                    }
                },
                modifier = Modifier.fillMaxSize(),
            )
        } else {
            Text("Camera permission is required to scan codes.")
        }

        (state as? ScanState.Detected)?.let { detected ->
            LaunchedEffect(detected.code) { onCodeScanned(detected.code) }
        }
    }

    DisposableEffect(Unit) {
        onDispose { cameraController.stop() }
    }
}
```

## Key Insights

- Always close the `ImageProxy`, and do it in `addOnCompleteListener` rather than the success callback. A leaked proxy stalls `ImageAnalysis` after a small number of frames, which looks like a camera freeze rather than a logic bug.
- Pass `imageInfo.rotationDegrees` into `InputImage`. Hard-coded zero rotation is the most common cause of "works on my phone, fails on a tablet" scanner reports.
- `STRATEGY_KEEP_ONLY_LATEST` plus a single-thread executor is the right default. A multi-threaded analyzer burns battery for no accuracy gain, because duplicate frames are discarded anyway.
- Debounce in the ViewModel, not in the analyzer. The analyzer must not accumulate state, otherwise a camera restart after backgrounding can resurface a stale last-seen value.
- Restrict `setBarcodeFormats` to the formats you actually accept. Scanning for all formats adds per-frame latency, and an unintended format match (a PDF417 code on packaging) can hijack the result.
- Do not run ML Kit on the main thread. Even the bundled model takes tens of milliseconds per frame, which is enough to make the preview stutter.

## Next Steps

- Extend the pipeline with a camera overlay that draws the detected bounding box, scaling image coordinates to view coordinates.
- Add a fallback path using `androidx.mlkit` on-device text recognition for serial numbers that are printed rather than encoded.
- Investigate the Kotlin Android performance engineering syllabus for frame-time profiling and baseline profile generation.
- Read the Kotlin Java interop and migration guide if you are moving an existing Java-based scanner module into Kotlin.

## Conclusion

A working barcode scanner is four collaborating pieces: a CameraX session that binds preview and analysis to the lifecycle, an analyzer that converts frames to `InputImage` with correct rotation and always closes the proxy, an ML Kit client restricted to the formats you need, and a ViewModel that throttles duplicate detections. Everything else — permission flow, overlay coordinates, format selection — is refinement on top of that skeleton. Get the resource lifecycle right first, and the feature becomes reliable enough to put in front of warehouse staff on a cheap device in bad light.
