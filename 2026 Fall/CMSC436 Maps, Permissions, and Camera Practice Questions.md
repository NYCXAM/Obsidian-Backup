# CMSC436 Maps, Permissions, and Camera Practice Questions

Review note: [[CMSC436]]. Format based on the Spring 2026 Quiz 4 and Quiz 5 PDFs and keys. The prompts use short answers, true/false, multiple choice, and Kotlin blanks with supplied API signatures. Try each set in 10 minutes before opening the answer key.

Assume Kotlin imports and named variables are available. For code questions inside `MainActivity`, `this` refers to the activity unless a callback or inner class is shown.

## Set A — Maps, geocoding, and Uver

**A1. One word.** After adding the Maps SDK dependency to the app module's Gradle file, what action should you take in Android Studio?
sync

**A2. True or false.** Adding the Maps API key metadata to `AndroidManifest.xml` by itself requires a Gradle project sync.

**A3. Two blanks.** Give the exact `android:name` value of the Maps API key `<meta-data>` entry and name the enclosing manifest element.

**A4. Two blanks.** `MainActivity` implements `OnMapReadyCallback`. `fragment` is a `SupportMapFragment` and the layout is already set.

```kotlin
fragment.getMapAsync(____)
override fun onMapReady(map: ____) { /* configure map */ }
```

**A5. One line.** Given `newLatLngZoom(location: LatLng, zoom: Float): CameraUpdate`, animate `map` to `pickup` at zoom 17.

**A6. Fill in the type and unit.** `map.addCircle(options)` returns a `Circle`. What is the type of `options`? Its radius argument `75.0` represents 75 what?

**A7. Select one.** A user types an address and the app needs a `LatLng`. Which call starts the lookup on API 33+?

- A. `geocoder.getFromLocation(query, 3, listener)`
- B. `geocoder.getFromLocationName(query, 3, listener)`
- C. `map.moveCamera(query)`
- D. `fragment.getMapAsync(query)`

**A8. Short answer.** `onGeocode(addresses)` receives an empty list after a lookup requested `maxResults = 3`. What does the `3` mean, and what should the callback do before reading `addresses[0]`? Which Geocoder method performs the reverse lookup from latitude and longitude?

**A9. Two lines.** The driver already has a `FirebaseDatabase` named `db` and a `LatLng` named `point`. Get a `DatabaseReference` for the literal path `"location"`, then write both coordinates together at that path. `setValue` accepts a value such as a map.

**A10. Trace the callbacks.** The rider attaches its Firebase listener in `onMapReady`. It receives an empty snapshot, then valid positions P1 and P2. For each snapshot, state what it should do with the map and car circle. Which app uses the timer in the lecture simulation?

## Set B — Permissions, GPS, and camera preview

**B1. Select all that apply.** The lecture app declares `CAMERA` and wants to use it. Which steps are appropriate?

- A. Put `<uses-permission android:name="android.permission.CAMERA" />` directly inside `<manifest>`.
- B. Check the existing grant before using the feature.
- C. Launch the permission request when needed and wait for its callback.
- D. Open the camera immediately after calling the permission launcher's `launch(...)`.

**B2. One line.** `permission` is a `String`. Inside `MainActivity`, fill in the expression that produces `true` when it is granted.

```kotlin
val granted: Boolean = ____
```

**B3. Fill in the types.** For each contract, supply the launcher input `I` and callback output `O`.

| Contract | I | O |
| --- | --- | --- |
| `RequestPermission()` | ___ | ___ |
| `RequestMultiplePermissions()` | ___ | ___ |
| `TakePicturePreview()` | ___ | ___ |

**B4. Two lines.** `contract` is a `RequestPermission` contract, `callback` handles its result, and `permissionLauncher` is already declared. Assign the launcher, then request `CAMERA`.

**B5. Select one.** A request for both `ACCESS_COARSE_LOCATION` and `ACCESS_FINE_LOCATION` returns coarse `true`, fine `false`. What access is granted?

- A. Approximate foreground location.
- B. Precise foreground location.
- C. Both are denied because a multiple-permission request is all or nothing.
- D. Background location.

**B6. Two lines.** Given `getFusedLocationProviderClient(context: Context): FusedLocationProviderClient` and `requestLocationUpdates(request: LocationRequest, listener: LocationListener, looper: Looper): Task<Void>`, obtain `client` and request updates with `request`, `handler`, and the activity's main looper. Assume the required permission has already been granted.

**B7. Short answer.** Complete `override fun onLocationChanged(location: ____)`. What unit does `location.distanceTo(other)` return? Does a request interval of `5000L` guarantee one update every five seconds?

**B8. Two lines.** `previewContract` is a `TakePicturePreview` contract, `results` is its callback, and `previewLauncher` has already been declared. Register it, then show the call the button handler makes after permission is available.

**B9. Complete the callback.** Given an `ImageView` named `imageView`, display only a successful camera preview result.

```kotlin
override fun onActivityResult(bitmap: Bitmap?) {
    // Fill in the body.
}
```

**B10. True or false.** `TakePicturePreview` requires a storage permission because its callback returns a bitmap.

## Answer key

### Set A

- **A1.** Sync.
- **A2.** False. A Gradle dependency edit calls for sync. Rebuild or rerun to apply the manifest-only change.
- **A3.** `com.google.android.geo.API_KEY`, inside `<application>`.
- **A4.** `this` and `GoogleMap`. The activity supplies the callback, and the fragment supplies the map through that callback.
- **A5.** `map.animateCamera(CameraUpdateFactory.newLatLngZoom(pickup, 17f))`.
- **A6.** `CircleOptions` and meters. The returned `Circle` represents the object already placed on the map.
- **A7.** B. `getFromLocationName` looks up coordinates from an address or place name.
- **A8.** Three is the maximum result count. Check `addresses.isNotEmpty()` or use `firstOrNull()` and handle no match before reading coordinates. Reverse geocoding uses `getFromLocation(latitude, longitude, maxResults, listener)`.
- **A9.** `val locationRef = db.getReference("location")`, then `locationRef.setValue(mapOf("latitude" to point.latitude, "longitude" to point.longitude))`.
- **A10.** Empty snapshot → leave the map as is and keep waiting for a valid position. P1 → center/zoom and draw the first circle. P2 → remove the previous circle, draw its replacement, and save the returned handle. The driver uses a timer to simulate location writes. The rider responds to Firebase events.

### Set B

- **B1.** A, B, and C. The permission result arrives asynchronously, so open the camera after a successful grant or when it was already granted.
- **B2.** `ContextCompat.checkSelfPermission(this, permission) == PackageManager.PERMISSION_GRANTED`.
- **B3.** `String → Boolean`, `Array<String> → Map<String, Boolean>`, `Void? → Bitmap?`. The preview launcher uses `launch(null)`. The old key gives `Void` and `Bitmap` as the type names for the preview.
- **B4.** `permissionLauncher = registerForActivityResult(contract, callback)`, then `permissionLauncher.launch(Manifest.permission.CAMERA)` when the request is needed.
- **B5.** A. The permission map can contain both granted and denied values in one result.
- **B6.** `val client = LocationServices.getFusedLocationProviderClient(this)`, then `client.requestLocationUpdates(request, handler, mainLooper)`.
- **B7.** `Location`. Distance is in meters. The interval requests a cadence in milliseconds and actual delivery may vary.
- **B8.** `previewLauncher = registerForActivityResult(previewContract, results)`, then `previewLauncher.launch(null)` in the button handler after permission is available.
- **B9.** `if (bitmap != null) imageView.setImageBitmap(bitmap)`. Cancellation can produce a null result.
- **B10.** False. The contract returns a thumbnail bitmap in memory for display.
