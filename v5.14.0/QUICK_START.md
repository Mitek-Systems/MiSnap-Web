# Quick Start Guide

Get your first MiSnap capture working in under 5 minutes.

## Prerequisites

1. MiSnap Web SDK package files
2. Valid license key (contact your Mitek Account team)
3. Web server (HTTPS required for camera access, except localhost)

## Step 1: Extract Package Files

Extract the SDK package to your web server root:

```
/your-web-root/
├── mitek-science-sdk.js
├── mitekSDK/
│   ├── app.css
│   ├── license_verifier_bin.js
│   ├── *.bundle.js
│   ├── *.wasm
│   └── ...
└── your-app.html
```

## Step 2: Create Hello World Page

Create a new file `helloworld.html`:

```html
<!doctype html>
<head>
  <link rel="stylesheet" href="mitekSDK/app.css" />
</head>
<body>
  <h2>MiSnap Hello World</h2>
  <p>Check the browser console for SDK output.</p>
  
  <script>
    function loadSDKSetup() {
      console.log("MiSnap Web SDK version: ", mitekScienceSDK.getVersion());
      
      // Listen for SDK errors
      mitekScienceSDK.on("SDK_ERROR", (err) => {
        console.error("SDK Error:", err);
        if (err.code === 4006) {
          console.warn("Invalid license - check your license key");
        }
      });
      
      // Preload document capture components
      mitekScienceSDK.cmd("COMPONENT_PRELOAD", {
        mitekSDKPath: "./mitekSDK/",
        preloadComponents: ["DOCUMENTS"],
        options: {
          license: "your-license-here"
        }
      });
    }
    
    window.addEventListener("load", loadSDKSetup);
  </script>
  <script src="mitek-science-sdk.js"></script>
</body>
</html>
```

## Step 3: Install Your License

Replace `"your-license-here"` with your actual license key:

```javascript
options: {
  license: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."  // Your license
}
```

## Step 4: Verify Installation

1. Open `http://localhost:8080/helloworld.html` in your browser
2. Open the browser developer tools (F12)
3. Check the **Console** tab for SDK version output
4. Check the **Network** tab for loaded files:
   - `mitek-science-sdk.js`
   - `mitek-mobile-web.bundle.js`
   - `mitekMobileWeb.worker.js`
   - `mitekMobileWeb.wasm`

### Expected Console Output

```
MiSnap Web SDK version: 5.14.0
```

### If You See License Errors

```
Error: {code: 4006, type: "INVALID_LICENSE", status: "failure"}
```

This means your license is invalid or expired. Contact Mitek support.

## Step 5: Add Your First Capture

Extend the page to capture a driver's license with hint messages:

```html
<!doctype html>
<head>
  <link rel="stylesheet" href="mitekSDK/app.css" />
</head>
<body>
  <h2>MiSnap Document Capture</h2>
  <button id="captureBtn">Capture Driver's License</button>
  <div id="result"></div>
  
  <script>
    const license = "your-license-here";
    
    // Hint messages for user guidance during capture
    const captureHints = {
      MITEK_ERROR_GLARE: "Too much glare on document",
      MITEK_ERROR_FOUR_CORNER: "Document not found yet",
      MITEK_ERROR_TOO_DARK: "Not enough light",
      MITEK_ERROR_FOCUS: "Focusing",
      MITEK_ERROR_MRZ_MISSING: "Bottom text should be visible",
      MITEK_ERROR_MIN_PADDING: "Too close",
      MITEK_ERROR_HORIZONTAL_FILL: "Too far away",
      MITEK_ERROR_LOW_CONTRAST: "Background not dark enough",
      MITEK_ERROR_BUSY_BACKGROUND: "Background too busy",
      MITEK_ERROR_SKEW_ANGLE: "Angle too large",
      MITEK_ERROR_PERPENDICULAR_DOCUMENT: "Document not aligned"
    };
    
    function setupSDK() {
      // Handle errors
      mitekScienceSDK.on("SDK_ERROR", (err) => {
        console.error("Error:", err);
      });
      
      // Handle real-time feedback and show hints
      mitekScienceSDK.on("FRAME_PROCESSING_FEEDBACK", (result) => {
        const { key } = result;
        if (!key) return;
        
        const hintText = captureHints[key];
        
        if (hintText) {
          mitekScienceSDK.cmd("SHOW_HINT", {
            options: { hintText }
          });
        }
      });
      
      // Handle capture result
      mitekScienceSDK.on("FRAME_CAPTURE_RESULT", (result) => {
        if (result.response.status === "success") {
          document.getElementById("result").innerHTML = 
            "<img src=\"" + result.response.imageData + "\" width=\"400\" />";
        } else {
          console.log("Capture failed:", result.response.warnings);
        }
      });
      
      // Preload components
      mitekScienceSDK.cmd("COMPONENT_PRELOAD", {
        mitekSDKPath: "./mitekSDK/",
        preloadComponents: ["DOCUMENTS"],
        options: { license }
      });
      
      // Button click handler
      document.getElementById("captureBtn").addEventListener("click", () => {
        mitekScienceSDK.cmd("CAPTURE_AND_PROCESS_FRAME", {
          mode: "AUTO_CAPTURE",
          documentType: "DL_FRONT",
          mitekSDKPath: "./mitekSDK/",
          options: { license }
        });
      });
    }
    
    window.addEventListener("load", setupSDK);
  </script>
  <script src="mitek-science-sdk.js"></script>
</body>
</html>
```

The `FRAME_PROCESSING_FEEDBACK` event fires continuously during capture with a `key` indicating the current issue. Use this to display helpful hints that guide users to a successful capture.

## Step 6: Test the Capture

1. Access the page via **HTTPS** (or `http://localhost` for development)
2. Click "Capture Driver's License"
3. Allow camera permission when prompted
4. Follow the on-screen hints to capture your document
5. The captured image appears in the result div

## Try the Included Examples

The SDK package includes two example apps:

- **MiSnap Web SDK** (`examples/sdk/`): fully-featured capture page for all document types and configuration options
- **Digital ID** (`examples/digital-id/`): provider selection and encrypted StartFlow payload demo (offline by default; optional Mobile Verify providers list)

### Running the Examples

1. **Serve the examples** (HTTPS) from the package:

   ```bash
   cd examples
   npm start
   ```

   This serves the package root over HTTPS on port 8080 using the self-signed certs.

2. **Open the landing page** at `https://localhost:8080/examples/` and choose **MiSnap Web SDK** or **Digital ID**.

Your browser will warn about the self-signed certificate — proceed for local demo only.

The example pages include a license that works on localhost, so you can test all features immediately.

> **Note:** To deploy an example on your own domain, replace the license in that example’s HTML (`examples/sdk/index.html` or `examples/digital-id/digital-id-example.html`) with one configured for your domain.

### Digital ID Example

`npm start` serves the SDK examples. The Digital ID example page loads providers from `providers.sample.json` unless you configure the optional Mobile Verify backend. Without the backend, **Start Verification** only builds and displays the local encrypted StartFlow payload. With the backend configured, it shows how to handle the various verification flows and retrieve the user info.

Once running, go to: `https://localhost:8080/examples/digital-id/digital-id-example.html`

Your browser will warn about the self-signed certificate. Proceed for the local example page.

#### Live Mobile Verify (optional)

In `examples/digital-id-backend`, copy `digital-id-backend.config.example.js` to `digital-id-backend.config.js`, fill in your Mobile Verify credentials, then run `npm start` again. The same Node server obtains tokens and communicates with Mobile Verify.

> **Important:** This is intended for **local testing only**. Keep secrets on your machine. Do not commit `digital-id-backend.config.js`. Production apps should use a real backend similarly. Never embed client secrets in frontend JavaScript.

### SDK example features

The MiSnap Web SDK example lets you test:

- **Document types** - `DL_FRONT`, `PASSPORT`, `CHECK`, `BARCODE`, `SELFIE`, `VOICE`
- **Capture modes** - Auto, Manual, and Direct (image upload)
- **Configuration options** - Quality, hints, accessibility, video recording
- **Selfie options** - Smile detection, countdown timer
- **AI-based RTS** - Selfie, identity documents, and barcodes
- **Results display** - Captured images and SDK response data

### Example Files

```
/
└── /examples
    ├── index.html                  # Landing page (links to both examples)
    ├── package.json                # `npm start` → Node HTTPS server
    ├── server.js                   # Static files + optional Digital ID MV API
    ├── /digital-id-backend         # MV API handlers + config.example.js
    ├── /ssl                        # Self-signed demo certs
    ├── /sdk                        # Main SDK example page (index.html, mitek-sdk-example.*)
    ├── /digital-id                 # Digital ID example page
    └── /images                     # Favicon and sample test images
```

## Next Steps

- [Installation Guide](./INSTALLATION.md) - Full setup and configuration
- [Commands Reference](./commands/README.md) - All available SDK commands
- [Events Reference](./events/README.md) - Handling SDK events
- [Configuration Options](./configuration/README.md) - Customize capture behavior

## Troubleshooting

| Issue | Solution |
|-------|----------|
| Camera not starting | Ensure HTTPS (or localhost) and camera permissions |
| License error (4006) | Verify license key is correct |
| WASM error | Check server serves `.wasm` as `application/wasm` |
| Blank screen | Link `mitekSDK/app.css` stylesheet |
