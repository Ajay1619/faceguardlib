# FaceGuard

[![NuGet](https://img.shields.io/nuget/v/FaceGuard.svg)](https://www.nuget.org/packages/FaceGuard/)

On-device face registration and verification with anti-spoofing, device-integrity checks and optional geofencing,
for **.NET MAUI** apps on **Android** and **Windows**.

- Everything runs on the device. No server, no account, nothing is uploaded.
- You get back a **template** (a small biometric record) when a user registers. **You store it** wherever you like.
- To verify, you give FaceGuard the stored template(s) and a live camera. It tells you whether the person in front of
  the camera is real, in an allowed place, on a trustworthy device, and the same person as the template.
- Every result carries a stable code (`FG-*`), an English message and a suggestion, so your UI can guide the user.

> **Status:** `0.1.0-preview.1`. The pipeline, models, camera hooks and checks are implemented. Thresholds are
> starting values: calibrate them on your own devices and users before relying on them (see *Tuning* and
> *Honest limits*).

---

## Contents

1. [What is inside](#what-is-inside)
2. [Install](#install)
3. [Set up your app](#set-up-your-app)
4. [Quick start](#quick-start)
5. [API reference](#api-reference)
6. [Recipes](#recipes)
7. [Results, statuses and codes](#results-statuses-and-codes)
8. [Tuning](#tuning)
9. [Storing templates safely](#storing-templates-safely)
10. [Privacy](#privacy)
11. [Honest limits](#honest-limits)
12. [Out of scope](#out-of-scope)
13. [Licenses](#licenses)

---

## What is inside

| Part | What it does |
| --- | --- |
| **Detection** | YuNet finds the face and five landmarks. |
| **Recognition** | SFace (INT8) turns the aligned face into a 128-number embedding. Matching is cosine similarity. |
| **Anti-spoofing** | MiniFASNet V2 + V1SE plus screen-replay, print and planarity checks and a temporal check, fused into one spoof score. Optional active challenges (head turn, move closer). |
| **Quality guidance** | No face, several faces, too far/near, off-centre, too dark/bright/backlit, blurry, head pose. |
| **Device eligibility** | Tells you if this device can run FaceGuard and what will be limited. |
| **Environment checks** | Developer mode, USB/wireless debugging, debugger, root, emulator, hooking tools, virtual camera, mock location. Each can be set to ignore, warn or block. Optional server-verified attestation (for example Play Integrity). |
| **Geofence** | Optional circular allowed areas with accuracy, age and mock-location rules. |
| **Template tools** | Binary / Base64 / JSON serialization and optional AES-256-GCM encryption helpers. |
| **Camera view** | `FaceGuardCameraView`, a MAUI preview control with front/back camera selection. |

---

## Install

```powershell
dotnet add package FaceGuard
```

Package page: [FaceGuard on NuGet.org](https://www.nuget.org/packages/FaceGuard/).

Targets `net11.0-android` and `net11.0-windows10.0.19041.0` (and plain `net11.0` for non-UI code). A package built
with `-p:FaceGuardTargetNet10=true` also targets `net10.0-android` and `net10.0-windows10.0.19041.0`.

Minimum OS: Android 7.0 (API 24), Windows 10 version 1809 (build 17763).

The models are embedded in the package (about 14 MB); no download happens at run time.

---

## Set up your app

### 1. Register FaceGuard in `MauiProgram.cs`

```csharp
using FaceGuard.Options;

builder.UseFaceGuard(options =>
{
    options.Preset = FaceGuardPreset.Balanced;          // Fast, Balanced or HighSecurity
    options.Performance.Acceleration = AccelerationMode.Auto;
});
```

`UseFaceGuard` registers `IFaceGuard` for dependency injection and the camera view handler. Call it once.

### 2. Android permissions (`Platforms/Android/AndroidManifest.xml`)

```xml
<uses-permission android:name="android.permission.CAMERA" />
<uses-feature android:name="android.hardware.camera" android:required="false" />
<uses-feature android:name="android.hardware.camera.front" android:required="false" />

<!-- Only if you use a geofence -->
<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />
<uses-permission android:name="android.permission.ACCESS_COARSE_LOCATION" />
```

FaceGuard asks the user for camera (and, with a geofence, location) permission at run time. A refusal comes back as
`FG-DEV-PERM-CAMERA` / `FG-DEV-PERM-LOCATION`, never as a crash. FaceGuard needs no storage or internet permission.

### 3. Windows

Declare the **Webcam** capability (and **Location** if you use a geofence) in `Package.appxmanifest`.

### 4. Put the camera view on a page

```xml
<ContentPage xmlns:fg="clr-namespace:FaceGuard;assembly=FaceGuard" ...>
    <fg:FaceGuardCameraView x:Name="Camera" HeightRequest="360" />
</ContentPage>
```

| Property | Default | Meaning |
| --- | --- | --- |
| `UseFrontCamera` | `true` | Front (true) or back (false) camera. Applies the next time the camera starts. |
| `IsMirrored` | `true` | Mirror the preview (natural for a front camera). |
| `IsRunning` | `false` | Starts or stops the camera. FaceGuard starts and stops it for you during a call. |
| `ApplySystemBarInsets` | `false` | Android only. Pads the preview by system bars and cutout (use when drawing edge to edge). |
| `CameraFailed` | event | Raised if starting or stopping the camera fails. |

---

## Quick start

```csharp
public partial class FacePage : ContentPage
{
    private readonly IFaceGuard _guard;

    public FacePage(IFaceGuard guard)
    {
        InitializeComponent();
        _guard = guard;
    }

    // 1. Register a user
    private async void OnRegister(object? sender, EventArgs e)
    {
        var progress = new Progress<FaceGuardFeedback>(f => StatusLabel.Text = f.Message);

        var result = await _guard.EnrollAsync(new EnrollmentRequest
        {
            CameraView = Camera,
            SubjectId = "user-42",
            TemplateVectorCount = 3
        }, progress);

        if (result.Template is null)
        {
            await DisplayAlert("Registration failed", $"{result.Message} {result.Suggestion}", "OK");
            return;
        }

        // Store it yourself. See "Storing templates safely" for the encrypted version.
        await SecureStorage.SetAsync("face", result.Template.ToBase64());
    }

    // 2. Verify the user later
    private async void OnVerify(object? sender, EventArgs e)
    {
        var stored = FaceTemplate.FromBase64((await SecureStorage.GetAsync("face"))!);
        var progress = new Progress<FaceGuardFeedback>(f => StatusLabel.Text = f.Message);

        var result = await _guard.VerifyAsync(new VerificationRequest
        {
            CameraView = Camera,
            Candidates = [stored]
        }, progress);

        var accepted = result.MatchedTemplateId is not null &&
                       result.Status is FaceGuardStatus.Success or FaceGuardStatus.Warning;

        await DisplayAlert(accepted ? "Welcome" : "Not verified", result.Message, "OK");
    }
}
```

---

## API reference

### `IFaceGuard`

Resolve it from dependency injection. Every method is asynchronous, accepts a `CancellationToken` and never throws
for an ordinary failure: check the result's `Status` and `Code` instead. (Argument mistakes, such as a request with
no camera, throw `ArgumentException`.)

| Method | Use it to |
| --- | --- |
| `CheckDeviceEligibilityAsync()` | Find out, before showing any face UI, whether this device can run FaceGuard and what will be limited. Returns `DeviceEligibilityReport`. |
| `EnrollAsync(EnrollmentRequest, IProgress<FaceGuardFeedback>?)` | Register a face. Returns `EnrollmentResult` with a `FaceTemplate` for you to store. |
| `VerifyAsync(VerificationRequest, IProgress<FaceGuardFeedback>?)` | Match a live face against one or many stored templates (1:1 or 1:N). Returns `VerificationResult`. |
| `VerifyImageAsync(ReadOnlyMemory<byte>, VerificationRequest)` | Match one JPEG/PNG photo. Always adds `FG-LIVE-LIMITED`, because one photo cannot prove liveness over time. |
| `CheckEnvironmentAsync()` | Run only the environment checks (root, developer mode, ...), without the camera. Returns `EnvironmentReport`. |
| `WarmUpAsync()` | Load the models and run one dummy inference, so the user's first check is not slow. Safe to call more than once. Call it when your login or attendance page opens. |

### `EnrollmentRequest`

| Property | Default | Meaning |
| --- | --- | --- |
| `CameraView` or `FrameSource` | (required) | Preview control to capture from, or your own frame source (advanced). Set one. |
| `SubjectId` | `null` | Label you want stored in the template (at most 255 UTF-8 bytes). |
| `TemplateVectorCount` | `3` | Frames kept in the template, 1 to 5. |
| `ReturnThumbnail` | `false` | Also return a JPEG of the best frame in `EnrollmentResult.Thumbnail`. |
| `Location` | `null` | `LocationPolicy` for this call; overrides the global one. |
| `LeaveCameraRunning` | `false` | Keep the camera open after the call (you must stop it yourself). |
| `Timeout` | 20 s | Time allowed for the whole enrollment. |

### `VerificationRequest`

| Property | Default | Meaning |
| --- | --- | --- |
| `Candidates` | empty | Templates you loaded from your storage. One template is a 1:1 check; several is 1:N. |
| `CameraView` or `FrameSource` | (required) | As above. |
| `Liveness` | preset default | `LivenessLevel.Passive`, `Active` or `Strict`. |
| `MatchThreshold` | configured value | Cosine threshold, -1 to 1, for this call only. |
| `Location` | `null` | Per-call location policy. |
| `LeaveCameraRunning` | `false` | Keep the camera open after the call. |
| `Timeout` | 15 s | Time allowed for the whole verification. |

### Results

All results inherit `FaceGuardResult`:

| Member | Meaning |
| --- | --- |
| `Status` | `Success`, `Warning`, `Error`, `FraudDetected` or `NotRecognized`. |
| `Code` | Stable code such as `FG-ENV-DEVMODE`. Use this in your code, not the message text. |
| `Message` | English message for the user. |
| `Suggestion` | What the user can do next, or `null`. |
| `Issues` | Every problem found, not only the first. |
| `Diagnostics` | Timings, scores, model IDs, acceleration used, device summary, metrics. Never images or templates. |
| `Explain()` | Multi-line text report for your logs. Contains no images, templates, subject IDs or coordinates. |

Extra members:

| Type | Extra members |
| --- | --- |
| `EnrollmentResult` | `Template` (store this), `Thumbnail`. |
| `VerificationResult` | `MatchedTemplateId`, `MatchedSubjectId`, `Similarity`, `LivenessScore`, `Location` (`LocationCheckResult`: latitude, longitude, accuracy, `IsMock`, distance to every fence, nearest fence). |
| `EnvironmentReport` | `Checks`: every check with `Code`, `State` (`Pass`, `Fail`, `Unknown`) and `Evidence`. `Unknown` is never treated as a pass. |
| `DeviceEligibilityReport` | `Level` (`Full`, `Reduced`, `NotEligible`), `CanEnroll`, `CanVerify`, `Features` (id, name, required/recommended/optional, supported/degraded/missing/unknown, message, how to fix), `SkippedChecks`, `Summary`. |

### `FaceGuardFeedback` (live guidance)

Pass an `IProgress<FaceGuardFeedback>` to `EnrollAsync` / `VerifyAsync` and show the text while the user is in front
of the camera.

| Member | Meaning |
| --- | --- |
| `Stage` | `Preflight`, `CameraStarting`, `Capturing`, `Detecting`, `Liveness`, `Challenge`, `Matching`, `Locating`, `Done`. |
| `Code` | For example `FG-Q-DARK`. |
| `Message` | English text to show ("Move closer", "More light needed", ...). |
| `Progress` | 0 to 1, suitable for a progress bar. |

### `FaceTemplate`

| Member | Meaning |
| --- | --- |
| `Id`, `SubjectId`, `ModelId`, `Quality`, `CreatedUtc` | Metadata. A template only matches while the model ID is the same. |
| `ToBytes()` / `FromBytes(...)` | Compact binary form for a BLOB or file. Not encrypted. |
| `ToBase64()` / `FromBase64(...)` | The same as Base64 text. |
| `ToJson()` / `FromJson(...)` | JSON for debugging or document databases. Not encrypted, no checksum. |

`From*` methods throw `FormatException` when the data is damaged or unsupported.

### Template protection

| Member | Meaning |
| --- | --- |
| `FaceTemplateProtector.Protect(template, key)` | AES-256-GCM encryption of a template. Key is 32 random bytes. |
| `FaceTemplateProtector.Unprotect(bytes, key)` | Decrypts. Throws `CryptographicException` for a wrong key or tampered data. |
| `FaceTemplateKeyStore.GetOrCreateKeyAsync(keyId)` | Creates and keeps the key in MAUI `SecureStorage` (Android Keystore-backed on Android). |
| `FaceTemplateKeyStore.Remove(keyId)` | Deletes the key. Templates protected with it become unreadable. |

### `FaceGuardCodes`

Every code as a constant, grouped as `FaceGuardCodes.Env`, `.Dev`, `.Quality`, `.Fraud`, `.Match`, `.Geo`,
`.Feedback` and `.Sys`. Compare against these instead of typing strings.

---

## Recipes

### Check the device first

```csharp
var report = await _guard.CheckDeviceEligibilityAsync();

if (!report.CanVerify)
{
    await DisplayAlert("Face check not available", report.Summary, "OK");
    return; // fall back to PIN or password
}
```

`Level` is `Reduced` when the device works but something is limited (for example no hardware acceleration or no
autofocus). Read `report.Features` to see which feature and how the user can fix it.

### Warm up when the page opens

```csharp
protected override async void OnAppearing()
{
    base.OnAppearing();
    await _guard.WarmUpAsync();
}
```

### Register with a thumbnail

```csharp
var result = await _guard.EnrollAsync(new EnrollmentRequest
{
    CameraView = Camera,
    SubjectId = employeeId,
    TemplateVectorCount = 3,
    ReturnThumbnail = true
});

if (result.Template is not null && result.Thumbnail is not null)
    Avatar.Source = ImageSource.FromStream(() => new MemoryStream(result.Thumbnail));
```

### Verify against many people (1:N)

```csharp
var all = await LoadAllTemplatesFromMyDatabaseAsync();   // List<FaceTemplate>

var result = await _guard.VerifyAsync(new VerificationRequest
{
    CameraView = Camera,
    Candidates = all
});

if (result.MatchedTemplateId is not null)
    Console.WriteLine($"Hello {result.MatchedSubjectId} (score {result.Similarity:0.00})");
```

### Verify a single photo

```csharp
byte[] jpeg = await File.ReadAllBytesAsync(path);

var result = await _guard.VerifyImageAsync(jpeg, new VerificationRequest { Candidates = [stored] });
// result.Issues always contains FG-LIVE-LIMITED: a photo cannot prove liveness.
```

### Require a challenge for sensitive actions

```csharp
var result = await _guard.VerifyAsync(new VerificationRequest
{
    CameraView = Camera,
    Candidates = [stored],
    Liveness = LivenessLevel.Active     // Passive, Active (one challenge) or Strict (two challenges)
});
```

Challenge instructions arrive through the feedback callback (`Stage == Challenge`).

### Run only the environment checks

```csharp
var env = await _guard.CheckEnvironmentAsync();

if (env.Status is FaceGuardStatus.Error)
    Console.WriteLine(env.Explain());

foreach (var check in env.Checks)
    Console.WriteLine($"{check.Code}: {check.State} ({check.Evidence})");
```

### Restrict to allowed places (geofence)

```csharp
var office = new LocationPolicy
{
    Enabled = true,
    AllowedAreas =
    [
        new GeoFence("hq", "Head office", 12.9716, 77.5946, 150, DistanceUnit.Meters),
        new GeoFence("plant", "Plant", 13.0827, 80.2707, 1, DistanceUnit.Kilometers)
    ],
    MaxAccuracyMeters = 50,
    MaxFixAge = TimeSpan.FromSeconds(20),
    BlockOnMockLocation = true
};

// For every call: builder.UseFaceGuard(o => o.Location = office);
// Or for one call:
var result = await _guard.VerifyAsync(new VerificationRequest
{
    CameraView = Camera,
    Candidates = [stored],
    Location = office
});

if (result.Location is { Performed: true } loc)
    Console.WriteLine($"Allowed: {loc.Allowed}, nearest: {loc.NearestFenceId}");
```

Location and camera checks run in parallel. Location needs the location permission and the phone's location switch on
(`FG-DEV-PERM-LOCATION`, `FG-DEV-LOCATIONOFF`).

### Decide what each environment check does

```csharp
builder.UseFaceGuard(o =>
{
    o.Environment.Root = CheckAction.Block;
    o.Environment.Emulator = CheckAction.Warn;
    o.Environment.DeveloperMode = CheckAction.Warn;    // handy while you build your app
    o.Environment.VirtualCamera = CheckAction.Block;
    o.Environment.MockLocation = CheckAction.Block;    // only used when a location policy is enabled
});
```

`CheckAction` is `Ignore` (do nothing), `Warn` (continue and report a warning) or `Block` (stop with an error).
`Environment.AllowDuringDebugBuild` exists but is **not enforced yet**; use `Warn` while developing.

### Trust a server-verified device verdict (recommended for high-value use)

Local checks can be defeated on a modified device. For a trustworthy verdict, implement `IIntegrityAttestor`: request
a Play Integrity token in your app, send it to **your** server, and return the server's decision.

```csharp
public sealed class MyAttestor : IIntegrityAttestor
{
    public async Task<AttestationVerdict> AttestAsync(CancellationToken ct)
    {
        var trusted = await MyServer.CheckDeviceAsync(ct);   // your code
        return new AttestationVerdict(trusted, trusted ? "server: genuine" : "server: failed");
    }
}

builder.UseFaceGuard(o => o.IntegrityAttestor = new MyAttestor());
```

A failing verdict is reported as `FG-ENV-ROOT` and follows `Environment.Root`. A timeout or error counts as
"unknown", never as a pass (`IntegrityAttestationTimeout`, default 8 s). FaceGuard never sees the token.

### Several appearances of one person

Embeddings change when someone shaves, grows a beard, changes glasses or makeup. A single template may then fail to
match. Store more than one template per person and pass them all:

```csharp
Candidates = [templateClean, templateBeard]   // same person, two looks
```

---

## Results, statuses and codes

### How to read a result

| `Status` | Meaning | What to do |
| --- | --- | --- |
| `Success` | All good. | Accept (for a verification, check `MatchedTemplateId`). |
| `Warning` | It worked, but something is worth knowing (single-image mode, no acceleration, near a geofence edge). | Usually accept; log or show the message. |
| `Error` | Could not proceed: environment, device, permission, quality timeout or a system problem. | Show `Message` and `Suggestion`. |
| `FraudDetected` | A spoof or tampering attempt is strongly suspected. | Reject; consider a stricter fallback. |
| `NotRecognized` | A live, real face was seen but no template matched. | Let the user retry or use a fallback. |

### Codes

| Group | Codes |
| --- | --- |
| Environment | `FG-ENV-DEVMODE`, `-USBDEBUG`, `-WIFIDEBUG`, `-DEBUGGER`, `-ROOT`, `-EMULATOR`, `-HOOKING`, `-VIRTCAM`, `-MOCKLOC`, `-OK`, `-UNKNOWN` |
| Device | `FG-DEV-NOCAMERA`, `-NOFRONTCAM`, `-PERM-CAMERA`, `-PERM-LOCATION`, `-LOCATIONOFF`, `-OS`, `-ABI`, `-MEMORY`, `-NOACCEL`, `-NOAUTOFOCUS`, `-NOSENSORS` |
| Image quality | `FG-Q-NOFACE`, `-MULTI`, `-FAR`, `-NEAR`, `-OFFCENTER`, `-DARK`, `-BRIGHT`, `-BACKLIT`, `-BLUR`, `-OCCLUDED`, `-POSE`, `-TIMEOUT` |
| Fraud and liveness | `FG-FRAUD-PRINT`, `-SCREEN`, `-MASK`, `-SPOOF`, `-CHALLENGE`; `FG-LIVE-LIMITED` |
| Matching | `FG-OK`, `FG-ENROLL-OK`, `FG-MATCH-NONE`, `-LOW`, `-NOCANDIDATES`, `-MODEL` |
| Geofence | `FG-GEO-OUTSIDE`, `-NOFIX`, `-ACCURACY`, `-STALE`, `-EDGE` |
| Live feedback | `FG-FB-CAPTURING`, `-LOCATING`, `-DONE` |
| System | `FG-SYS-MODEL`, `-RUNTIME`, `-TIMEOUT`, `-CANCELLED`, `-INTERNAL` |

Use the constants in `FaceGuardCodes` when you branch on them.

---

## Tuning

### Presets

| | Fast | Balanced (default) | HighSecurity |
| --- | --- | --- | --- |
| Match threshold (cosine) | 0.34 | 0.363 | 0.45 |
| Liveness frames | 3 | 6 | 10 |
| Liveness level | Passive | Passive | Active |
| Spoof threshold (lower is stricter) | 0.55 | 0.45 | 0.35 |
| Min face width | 20 % | 25 % | 30 % |
| Min sharpness | 40 | 80 | 120 |
| Root / emulator | Warn | Block | Block |

Values you set explicitly always win over the preset, whatever the order.

### Individual settings

```csharp
builder.UseFaceGuard(o =>
{
    o.Preset = FaceGuardPreset.Balanced;

    o.Recognition.MatchThreshold = 0.40f;          // higher: fewer false accepts, more false rejects
    o.Liveness.SpoofThreshold = 0.40f;             // lower: stricter
    o.Liveness.RequiredFrames = 8;
    o.Liveness.DefaultLevel = LivenessLevel.Passive;

    o.Quality.MinFaceWidth = 0.25f;                // fraction of the frame width
    o.Quality.MinBrightness = 60;                  // mean luminance 0..255
    o.Quality.MaxYawDegrees = 20;                  // also MaxPitchDegrees, MaxRollDegrees

    o.Performance.Profile = DeviceProfile.Auto;    // Lite, Balanced or Performance are also available
    o.Performance.MaxFps = 15;
    o.Performance.Acceleration = AccelerationMode.Auto;   // Cpu, Gpu or Xnnpack are opt-in
    o.Performance.AdaptiveControl = true;          // lowers work on hot or slow devices
    o.Performance.WarmupOnInit = true;
    o.Performance.CollectMetrics = true;           // numbers only, never images

    o.CustomModelDirectory = null;                 // folder with replacement model files
});
```

**Calibrate the match threshold on your own data.** Collect genuine pairs (the same person on different days, in
different lighting, with and without glasses or facial hair) and impostor pairs, look at the score distributions, and
pick a threshold from them. Do not lower the threshold just to make one user pass; that raises false accepts for
everyone.

---

## Storing templates safely

A template is derived biometric data. Plain `ToBase64()` is not encrypted. Encrypt it before it touches disk or a
database:

```csharp
var key = await FaceTemplateKeyStore.GetOrCreateKeyAsync();

// save
byte[] blob = FaceTemplateProtector.Protect(template, key);
await File.WriteAllBytesAsync(path, blob);

// load
var template = FaceTemplateProtector.Unprotect(await File.ReadAllBytesAsync(path), key);
```

- Keep the key in `FaceTemplateKeyStore` (secure store), not in code or settings.
- On Android, exclude the SecureStorage preferences file from Auto Backup. Otherwise a restored backup has the
  encrypted templates but not the key, and users must register again.
- Delete a user's template when they ask, and when it is no longer needed.
- Tell users plainly what the template is for.

---

## Privacy

- Frames stay in memory and are overwritten. Nothing is uploaded by FaceGuard.
- Diagnostics contain timings and scores, never pixels or embeddings.
- `Explain()` leaves out images, templates, subject IDs and coordinates.
- A template is biometric data. You need consent and a retention policy. In many places the law treats it as
  sensitive personal data.

---

## Honest limits

1. Client-side checks cannot be tamper-proof on a rooted or modified device. For a trustworthy verdict use
   `IIntegrityAttestor` with a server.
2. The default thresholds are starting values, not measured guarantees. Calibrate on your data and devices.
3. A big change in appearance (clean-shaven to full beard, heavy makeup, very different eyebrows or hair) can lower
   the similarity score under the threshold. The model has no special handling for it. Store a second template, or
   fall back to another check, for those users.
4. Liveness uses MiniFASNet models plus heuristics. It is **not** certified presentation-attack detection
   (ISO 30107-3) and can be fooled by good attacks.
5. This is not a government-ID or forensic identity system. It cannot prove who a person legally is.
6. Check every model licence before a commercial release (see `THIRD-PARTY-NOTICES.md`).
7. Face templates are sensitive biometric data. You need consent and a retention policy.
8. Windows uses CPU ONNX Runtime by default. An optional DirectML package variant exists, but results can differ
   slightly between platforms. On Android 15+ the NNAPI accelerator is skipped in `Auto` mode.
9. Virtual-camera detection on Android currently reports "unknown"; there is no reliable local test.
10. Test on your target devices. The repository notes say the code has not yet been exercised across a range of
    real devices.

## Out of scope

- Server-side identity verification, government-ID matching, surveillance, emotion or demographic inference.
- Tamper-proofing a compromised OS, obfuscation and DRM.
- Medical or legal decisions of any kind.
- iOS and macOS (Android and Windows only for now).

---

## Licenses

FaceGuard is MIT licensed. Copyright (c) 2026 Ajay Shanmugavel.

The package embeds third-party models and uses third-party libraries under their own licenses (YuNet: MIT;
SFace and MiniFASNet: Apache-2.0). Full texts and attributions are in `THIRD-PARTY-NOTICES.md`, which ships inside
the package.
