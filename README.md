name: Build J. DILAN RETOUCHING APK

on:
  workflow_dispatch:
  push:
    branches: [ "**" ]

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Set up JDK 17
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: "17"

      - name: Setup Gradle
        uses: gradle/actions/setup-gradle@v4
        with:
          gradle-version: "8.6"

      - name: Create App Files & Build APK
        run: |
          mkdir -p app/src/main/java/com/jdilan/retouching
          mkdir -p app/src/main/res/layout
          mkdir -p app/src/main/res/values
          mkdir -p app/src/main/assets/www

          cat << 'EOF' > settings.gradle
          rootProject.name = "J. DILAN RETOUCHING"
          include(":app")
          EOF

          cat << 'EOF' > gradle.properties
          org.gradle.jvmargs=-Xmx2048m -Dfile.encoding=UTF-8
          android.useAndroidX=true
          android.nonTransitiveRClass=true
          EOF

          cat << 'EOF' > build.gradle
          buildscript {
            repositories {
              google()
              mavenCentral()
            }
            dependencies {
              classpath "com.android.tools.build:gradle:8.3.2"
            }
          }
          allprojects {
            repositories {
              google()
              mavenCentral()
            }
          }
          EOF

          cat << 'EOF' > app/build.gradle
          plugins {
            id "com.android.application"
          }
          android {
            namespace "com.jdilan.retouching"
            compileSdk 34
            defaultConfig {
              applicationId "com.jdilan.retouching"
              minSdk 24
              targetSdk 34
              versionCode 1
              versionName "1.0"
            }
            buildTypes {
              release { minifyEnabled false }
              debug { minifyEnabled false }
            }
            compileOptions {
              sourceCompatibility JavaVersion.VERSION_17
              targetCompatibility JavaVersion.VERSION_17
            }
          }
          dependencies {
            implementation "androidx.appcompat:appcompat:1.6.1"
            implementation "com.google.android.material:material:1.11.0"
          }
          EOF

          cat << 'EOF' > app/src/main/AndroidManifest.xml
          <?xml version="1.0" encoding="utf-8"?>
          <manifest xmlns:android="http://schemas.android.com/apk/res/android">
            <uses-permission android:name="android.permission.READ_MEDIA_IMAGES" />
            <uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE" android:maxSdkVersion="32" />
            <uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="28" />
            <application
              android:allowBackup="true"
              android:label="@string/app_name"
              android:supportsRtl="true"
              android:theme="@style/Theme.JDilanRetouching">
              <activity
                android:name=".MainActivity"
                android:exported="true"
                android:configChanges="orientation|screenSize|keyboardHidden">
                <intent-filter>
                  <action android:name="android.intent.action.MAIN" />
                  <category android:name="android.intent.category.LAUNCHER" />
                </intent-filter>
              </activity>
            </application>
          </manifest>
          EOF

          cat << 'EOF' > app/src/main/res/values/strings.xml
          <resources>
            <string name="app_name">J. DILAN RETOUCHING</string>
          </resources>
          EOF

          cat << 'EOF' > app/src/main/res/values/themes.xml
          <resources>
            <style name="Theme.JDilanRetouching" parent="Theme.Material3.Dark.NoActionBar">
              <item name="colorPrimary">#0078D4</item>
              <item name="android:statusBarColor">#121212</item>
              <item name="android:navigationBarColor">#121212</item>
            </style>
          </resources>
          EOF

          cat << 'EOF' > app/src/main/res/layout/activity_main.xml
          <?xml version="1.0" encoding="utf-8"?>
          <FrameLayout xmlns:android="http://schemas.android.com/res/android"
            android:layout_width="match_parent"
            android:layout_height="match_parent"
            android:background="#121212">
            <WebView
              android:id="@+id/retouchWebView"
              android:layout_width="match_parent"
              android:layout_height="match_parent" />
          </FrameLayout>
          EOF

          cat << 'EOF' > app/src/main/java/com/jdilan/retouching/MainActivity.java
          package com.jdilan.retouching;

          import android.app.Activity;
          import android.content.ContentValues;
          import android.content.Intent;
          import android.net.Uri;
          import android.os.Build;
          import android.os.Bundle;
          import android.os.Environment;
          import android.provider.MediaStore;
          import android.util.Base64;
          import android.webkit.ValueCallback;
          import android.webkit.WebChromeClient;
          import android.webkit.WebSettings;
          import android.webkit.WebView;
          import android.webkit.WebViewClient;
          import android.widget.Toast;

          import androidx.activity.result.ActivityResultLauncher;
          import androidx.activity.result.contract.ActivityResultContracts;
          import androidx.appcompat.app.AppCompatActivity;

          import java.io.OutputStream;

          public class MainActivity extends AppCompatActivity {
            private WebView webView;
            private ValueCallback<Uri[]> filePathCallback;

            private final ActivityResultLauncher<Intent> fileChooserLauncher =
                registerForActivityResult(new ActivityResultContracts.StartActivityForResult(), result -> {
                  if (filePathCallback == null) return;
                  Uri[] results = null;
                  if (result.getResultCode() == Activity.RESULT_OK && result.getData() != null) {
                    String dataString = result.getData().getDataString();
                    if (dataString != null) {
                      results = new Uri[]{Uri.parse(dataString)};
                    }
                  }
                  filePathCallback.onReceiveValue(results);
                  filePathCallback = null;
                });

            @Override
            protected void onCreate(Bundle savedInstanceState) {
              super.onCreate(savedInstanceState);
              setContentView(R.layout.activity_main);

              webView = findViewById(R.id.retouchWebView);
              WebSettings settings = webView.getSettings();
              settings.setJavaScriptEnabled(true);
              settings.setDomStorageEnabled(true);
              settings.setAllowFileAccess(true);
              settings.setAllowContentAccess(true);

              webView.setWebViewClient(new WebViewClient());
              webView.setWebChromeClient(new WebChromeClient() {
                @Override
                public boolean onShowFileChooser(WebView view, ValueCallback<Uri[]> callback,
                                                 FileChooserParams params) {
                  if (filePathCallback != null) {
                    filePathCallback.onReceiveValue(null);
                  }
                  filePathCallback = callback;
                  Intent intent = params.createIntent();
                  intent.setType("image/*");
                  try {
                    fileChooserLauncher.launch(intent);
                  } catch (Exception e) {
                    filePathCallback = null;
                    Toast.makeText(MainActivity.this, "Cannot open gallery", Toast.LENGTH_SHORT).show();
                    return false;
                  }
                  return true;
                }
              });

              webView.setDownloadListener((url, userAgent, contentDisposition, mimeType, contentLength) -> {
                if (url != null && url.startsWith("data:image/")) {
                  saveBase64ImageToGallery(url);
                }
              });

              webView.loadUrl("file:///android_asset/www/index.html");
            }

            private void saveBase64ImageToGallery(String dataUrl) {
              try {
                String[] parts = dataUrl.split(",");
                if (parts.length < 2) return;
                byte[] bytes = Base64.decode(parts[1], Base64.DEFAULT);

                String fileName = "J_DILAN_RETOUCH_" + System.currentTimeMillis() + ".jpg";
                ContentValues values = new ContentValues();
                values.put(MediaStore.Images.Media.DISPLAY_NAME, fileName);
                values.put(MediaStore.Images.Media.MIME_TYPE, "image/jpeg");
                if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
                  values.put(MediaStore.Images.Media.RELATIVE_PATH, Environment.DIRECTORY_PICTURES + "/JDilanRetouching");
                  values.put(MediaStore.Images.Media.IS_PENDING, 1);
                }

                Uri uri = getContentResolver().insert(MediaStore.Images.Media.EXTERNAL_CONTENT_URI, values);
                if (uri != null) {
                  try (OutputStream os = getContentResolver().openOutputStream(uri)) {
                    if (os != null) os.write(bytes);
                  }
                  if (Build.VERSION.SDK_INT >= Build.VERSION_CODES.Q) {
                    values.clear();
                    values.put(MediaStore.Images.Media.IS_PENDING, 0);
                    getContentResolver().update(uri, values, null, null);
                  }
                  Toast.makeText(this, "Saved to Gallery: " + fileName, Toast.LENGTH_LONG).show();
                }
              } catch (Exception e) {
                Toast.makeText(this, "Save failed: " + e.getMessage(), Toast.LENGTH_SHORT).show();
              }
            }

            @SuppressWarnings("deprecation")
            @Override
            public void onBackPressed() {
              if (webView != null && webView.canGoBack()) {
                webView.goBack();
              } else {
                super.onBackPressed();
              }
            }
          }
          EOF

          cat << 'EOF' > app/src/main/assets/www/index.html
          <!DOCTYPE html>
          <html lang="en">
          <head>
            <meta charset="UTF-8" />
            <meta name="viewport" content="width=device-width, initial-scale=1.0, maximum-scale=1.0, user-scalable=no" />
            <title>J. DILAN RETOUCHING</title>
            <style>
              * { box-sizing: border-box; -webkit-tap-highlight-color: transparent; }
              body { margin: 0; background: #121212; color: #f0f0f0; font-family: sans-serif; padding-bottom: 36px; }
              header { position: sticky; top: 0; z-index: 20; background: #1a1a1a; border-bottom: 1px solid #2d2d2d; padding: 13px 16px; display: flex; justify-content: space-between; align-items: center; }
              .brand { font-size: 14px; font-weight: 800; letter-spacing: 0.7px; color: #4cc2ff; }
              .upload-btn { background: #0078d4; color: #fff; padding: 8px 14px; border-radius: 8px; font-size: 13px; font-weight: 700; cursor: pointer; }
              input[type="file"] { display: none; }
              .preview-box { position: relative; width: 100%; max-width: 600px; margin: 12px auto; background: #1c1c1c; min-height: 230px; display: flex; align-items: center; justify-content: center; overflow: hidden; border-radius: 12px; border: 1px solid #2a2a2a; }
              .placeholder { color: #888; font-size: 13px; text-align: center; padding: 34px 20px; line-height: 1.5; }
              .compare-wrap { position: relative; width: 100%; display: none; user-select: none; }
              .compare-wrap img { display: block; width: 100%; height: auto; }
              .after-overlay { position: absolute; top: 0; left: 0; height: 100%; width: 100%; overflow: hidden; border-right: 2px solid #4cc2ff; }
              .after-overlay canvas { display: block; width: 100%; height: 100%; }
              .badge { position: absolute; top: 10px; background: rgba(0,0,0,0.68); color: #fff; font-size: 10px; padding: 4px 8px; border-radius: 6px; font-weight: 700; }
              .badge.before { right: 10px; }
              .badge.after { left: 10px; color: #4cc2ff; }
              .ba-bar { max-width: 600px; margin: 4px auto 12px; padding: 0 16px; display: none; }
              .ba-bar label { font-size: 11px; color: #aaa; display: flex; justify-content: space-between; margin-bottom: 4px; }
              .section { max-width: 600px; margin: 0 auto; padding: 0 16px; }
              .presets { display: flex; gap: 8px; overflow-x: auto; padding-bottom: 10px; margin-bottom: 6px; }
              .chip { background: #222; border: 1px solid #333; color: #ddd; padding: 7px 12px; border-radius: 20px; font-size: 12px; font-weight: 600; white-space: nowrap; cursor: pointer; }
              .chip.active { background: #0078d4; border-color: #0078d4; color: #fff; }
              .card { background: #1b1b1b; border: 1px solid #292929; border-radius: 12px; padding: 14px; }
              .slider-item { margin-bottom: 13px; }
              .slider-item:last-child { margin-bottom: 0; }
              .slider-head { display: flex; justify-content: space-between; font-size: 13px; margin-bottom: 5px; }
              .slider-val { color: #4cc2ff; font-weight: 700; }
              input[type="range"] { width: 100%; height: 6px; border-radius: 4px; background: #333; accent-color: #4cc2ff; }
              .actions { display: flex; gap: 10px; margin-top: 14px; }
              button.main-btn { flex: 1; padding: 14px; border: none; border-radius: 10px; font-size: 14px; font-weight: 700; cursor: pointer; }
              #btnSave { background: #1e8e3e; color: #fff; }
              #btnSave:disabled { background: #2d2d2d; color: #777; }
              #btnReset { background: #2c2c2c; color: #ddd; max-width: 92px; }
              #status { text-align: center; font-size: 12px; color: #aaa; margin: 10px 16px; }
            </style>
          </head>
          <body>
          <header>
            <div class="brand">J. DILAN RETOUCHING</div>
            <label class="upload-btn">+ Photo<input type="file" id="photoInput" accept="image/*" /></label>
          </header>
          <div class="preview-box">
            <div class="placeholder" id="placeholder">Tap <b>+ Photo</b> to pick a photo from your Android gallery.</div>
            <div class="compare-wrap" id="compareWrap">
              <img id="beforeImg" alt="Before" />
              <span class="badge before">BEFORE</span>
              <div class="after-overlay" id="afterOverlay"><canvas id="outCanvas"></canvas></div>
              <span class="badge after">AFTER</span>
            </div>
          </div>
          <div class="ba-bar" id="baBar">
            <label><span>Before / After Swipe</span><span id="baPct">100%</span></label>
            <input type="range" id="baSlider" min="0" max="100" value="100" />
          </div>
          <div id="status">J. DILAN RETOUCHING Android Ready</div>
          <div class="section">
            <div class="presets">
              <div class="chip active" data-preset="natural">Natural Portrait</div>
              <div class="chip" data-preset="wedding">Wedding Glow</div>
              <div class="chip" data-preset="clean">Studio Clean</div>
              <div class="chip" data-preset="cinema">Cinematic Grade</div>
            </div>
            <div class="card">
              <div class="slider-item"><div class="slider-head"><span>Exposure</span><span class="slider-val" id="v_exposure">0.00</span></div><input type="range" id="exposure" min="-1.5" max="1.5" step="0.05" value="0"></div>
              <div class="slider-item"><div class="slider-head"><span>White Balance (Warm/Cool)</span><span class="slider-val" id="v_white_balance">0</span></div><input type="range" id="white_balance" min="-60" max="60" step="1" value="0"></div>
              <div class="slider-item"><div class="slider-head"><span>Tint (Green/Magenta)</span><span class="slider-val" id="v_tint">0</span></div><input type="range" id="tint" min="-60" max="60" step="1" value="0"></div>
              <div class="slider-item"><div class="slider-head"><span>Color Balance</span><span class="slider-val" id="v_color_balance">0%</span></div><input type="range" id="color_balance" min="-1" max="1" step="0.05" value="0"></div>
              <div class="slider-item"><div class="slider-head"><span>Color Grading</span><span class="slider-val" id="v_color_grade">35%</span></div><input type="range" id="color_grade" min="0" max="1" step="0.05" value="0.35"></div>
              <div class="slider-item"><div class="slider-head"><span>Skin Tone Match</span><span class="slider-val" id="v_skin_tone">30%</span></div><input type="range" id="skin_tone" min="0" max="1" step="0.05" value="0.30"></div>
              <div class="slider-item"><div class="slider-head"><span>Pimple / Blemish Soften</span><span class="slider-val" id="v_pimple_remove">50%</span></div><input type="range" id="pimple_remove" min="0" max="1" step="0.05" value="0.50"></div>
              <div class="slider-item"><div class="slider-head"><span>Skin Retouch (Keep Texture)</span><span class="slider-val" id="v_skin_retouch">55%</span></div><input type="range" id="skin_retouch" min="0" max="1" step="0.05" value="0.55"></div>
              <div class="slider-item"><div class="slider-head"><span>High Details</span><span class="slider-val" id="v_high_details">45%</span></div><input type="range" id="high_details" min="0" max="1" step="0.05" value="0.45"></div>
              <div class="slider-item"><div class="slider-head"><span>Dodge &amp; Burn</span><span class="slider-val" id="v_dodge_burn">50%</span></div><input type="range" id="dodge_burn" min="0" max="1" step="0.05" value="0.50"></div>
            </div>
            <div class="actions">
              <button class="main-btn" id="btnSave" disabled>Save to Gallery</button>
              <button class="main-btn" id="btnReset">Reset</button>
            </div>
          </div>
          <script>
            const sliders = [
              { id: "exposure", suffix: "", dec: 2 },
              { id: "white_balance", suffix: "", dec: 0 },
              { id: "tint", suffix: "", dec: 0 },
              { id: "color_balance", suffix: "%", mult: 100, dec: 0 },
              { id: "color_grade", suffix: "%", mult: 100, dec: 0 },
              { id: "skin_tone", suffix: "%", mult: 100, dec: 0 },
              { id: "pimple_remove", suffix: "%", mult: 100, dec: 0 },
              { id: "skin_retouch", suffix: "%", mult: 100, dec: 0 },
              { id: "high_details", suffix: "%", mult: 100, dec: 0 },
              { id: "dodge_burn", suffix: "%", mult: 100, dec: 0 }
            ];
            const presets = {
              natural: { exposure: 0, white_balance: 0, tint: 0, color_balance: 0, color_grade: 0.35, skin_tone: 0.30, pimple_remove: 0.50, skin_retouch: 0.55, high_details: 0.45, dodge_burn: 0.50 },
              wedding: { exposure: 0.15, white_balance: 14, tint: 4, color_balance: 0.15, color_grade: 0.25, skin_tone: 0.55, pimple_remove: 0.65, skin_retouch: 0.65, high_details: 0.40, dodge_burn: 0.55 },
              clean:   { exposure: 0.10, white_balance: 0, tint: 0, color_balance: 0, color_grade: 0.10, skin_tone: 0.20, pimple_remove: 0.70, skin_retouch: 0.70, high_details: 0.55, dodge_burn: 0.45 },
              cinema:  { exposure: -0.10, white_balance: 8, tint: -4, color_balance: -0.15, color_grade: 0.70, skin_tone: 0.35, pimple_remove: 0.45, skin_retouch: 0.50, high_details: 0.50, dodge_burn: 0.65 }
            };
            const beforeImg = document.getElementById("beforeImg");
            const canvas = document.getElementById("outCanvas");
            const ctx = canvas.getContext("2d", { willReadFrequently: true });
            const afterOverlay = document.getElementById("afterOverlay");
            const baSlider = document.getElementById("baSlider");
            let origCanvas = document.createElement("canvas");
            let origCtx = origCanvas.getContext("2d", { willReadFrequently: true });
            let hasImage = false;
            let renderTimer = null;

            function updateLabels() {
              sliders.forEach(s => {
                const el = document.getElementById(s.id);
                const valEl = document.getElementById("v_" + s.id);
                const v = parseFloat(el.value);
                valEl.textContent = s.mult ? Math.round(v * s.mult) + s.suffix : v.toFixed(s.dec) + s.suffix;
              });
            }
            function syncCanvasSize() {
              if (!hasImage) return;
              canvas.style.width = beforeImg.clientWidth + "px";
              canvas.style.height = beforeImg.clientHeight + "px";
            }
            window.addEventListener("resize", syncCanvasSize);
            baSlider.addEventListener("input", () => {
              afterOverlay.style.width = baSlider.value + "%";
              document.getElementById("baPct").textContent = baSlider.value + "%";
            });
            function isSkinPixel(r, g, b) {
              const cb = 128 - 0.168736 * r - 0.331264 * g + 0.5 * b;
              const cr = 128 + 0.5 * r - 0.418688 * g - 0.081312 * b;
              return (r > 70 && g > 40 && b > 20 && r > g && r > b && Math.abs(r - g) > 10 && cb >= 77 && cb <= 127 && cr >= 133 && cr <= 173);
            }
            function renderRetouch() {
              if (!hasImage) return;
              const w = origCanvas.width, h = origCanvas.height;
              canvas.width = w; canvas.height = h;
              const srcData = origCtx.getImageData(0, 0, w, h);
              const s = srcData.data;
              const exp = parseFloat(document.getElementById("exposure").value);
              const wb = parseFloat(document.getElementById("white_balance").value);
              const tint = parseFloat(document.getElementById("tint").value);
              const cBal = parseFloat(document.getElementById("color_balance").value);
              const cGrade = parseFloat(document.getElementById("color_grade").value);
              const skinTone = parseFloat(document.getElementById("skin_tone").value);
              const pimpleAmt = parseFloat(document.getElementById("pimple_remove").value);
              const skinRet = parseFloat(document.getElementById("skin_retouch").value);
              const detAmt = parseFloat(document.getElementById("high_details").value);
              const dbAmt = parseFloat(document.getElementById("dodge_burn").value);
              const expGain = Math.pow(2, exp);
              const outImg = ctx.createImageData(w, h);
              const d = outImg.data;
              for (let i = 0; i < s.length; i += 4) {
                let r = s[i] * expGain, g = s[i + 1] * expGain, b = s[i + 2] * expGain;
                r += wb * 0.45 - tint * 0.25; g += tint * 0.45; b -= wb * 0.45 + tint * 0.25;
                r += cBal * 18; b -= cBal * 18;
                const lum = (0.299 * r + 0.587 * g + 0.114 * b) / 255;
                const sh = (1 - lum) * (1 - lum), hi = lum * lum;
                b += sh * 16 * cGrade; r += hi * 15 * cGrade; g += hi * 7 * cGrade;
                if (skinTone > 0 && isSkinPixel(r, g, b)) { r += 9 * skinTone; g += 4 * skinTone; b -= 5 * skinTone; }
                d[i] = Math.max(0, Math.min(255, r));
                d[i + 1] = Math.max(0, Math.min(255, g));
                d[i + 2] = Math.max(0, Math.min(255, b));
                d[i + 3] = 255;
              }
              const copy = new Uint8ClampedArray(d);
              const smoothStrength = Math.max(pimpleAmt, skinRet);
              for (let y = 1; y < h - 1; y++) {
                for (let x = 1; x < w - 1; x++) {
                  const idx = (y * w + x) * 4;
                  let r = copy[idx], g = copy[idx + 1], b = copy[idx + 2];
                  if (smoothStrength > 0 && isSkinPixel(r, g, b)) {
                    let sumR = 0, sumG = 0, sumB = 0, cnt = 0;
                    for (let dy = -1; dy <= 1; dy++) {
                      for (let dx = -1; dx <= 1; dx++) {
                        const nIdx = ((y + dy) * w + (x + dx)) * 4;
                        const nr = copy[nIdx], ng = copy[nIdx + 1], nb = copy[nIdx + 2];
                        if (Math.abs(r - nr) + Math.abs(g - ng) + Math.abs(b - nb) < 55 + pimpleAmt * 35) {
                          sumR += nr; sumG += ng; sumB += nb; cnt++;
                        }
                      }
                    }
                    if (cnt > 0) {
                      const avgR = sumR / cnt, avgG = sumG / cnt, avgB = sumB / cnt;
                      const detailR = r - avgR, detailG = g - avgG, detailB = b - avgB;
                      const k = smoothStrength * 0.65;
                      r = (avgR + detailR * (1 - smoothStrength * 0.25)) * (1 - k) + avgR * k + detailR * 0.35;
                      g = (avgG + detailG * (1 - smoothStrength * 0.25)) * (1 - k) + avgG * k + detailG * 0.35;
                      b = (avgB + detailB * (1 - smoothStrength * 0.25)) * (1 - k) + avgB * k + detailB * 0.35;
                    }
                  }
                  if (dbAmt > 0) {
                    const lCur = 0.299 * r + 0.587 * g + 0.114 * b;
                    const lUp = 0.299 * copy[idx - w * 4] + 0.587 * copy[idx - w * 4 + 1] + 0.114 * copy[idx - w * 4 + 2];
                    const lDn = 0.299 * copy[idx + w * 4] + 0.587 * copy[idx + w * 4 + 1] + 0.114 * copy[idx + w * 4 + 2];
                    const contour = (lCur - (lUp + lDn) * 0.5) * dbAmt * 0.55;
                    r += contour; g += contour; b += contour;
                  }
                  if (detAmt > 0) {
                    const lIdx = (y * w + x - 1) * 4, rIdx = (y * w + x + 1) * 4;
                    r += (r - (copy[lIdx] + copy[rIdx]) * 0.5) * detAmt * 0.7;
                    g += (g - (copy[lIdx + 1] + copy[rIdx + 1]) * 0.5) * detAmt * 0.7;
                    b += (b - (copy[lIdx + 2] + copy[rIdx + 2]) * 0.5) * detAmt * 0.7;
                  }
                  d[idx] = Math.max(0, Math.min(255, r));
                  d[idx + 1] = Math.max(0, Math.min(255, g));
                  d[idx + 2] = Math.max(0, Math.min(255, b));
                }
              }
              ctx.putImageData(outImg, 0, 0);
              syncCanvasSize();
              document.getElementById("status").textContent = "Updated live";
            }
            function scheduleRender() {
              updateLabels();
              if (!hasImage) return;
              clearTimeout(renderTimer);
              document.getElementById("status").textContent = "Applying...";
              renderTimer = setTimeout(renderRetouch, 80);
            }
            sliders.forEach(s => document.getElementById(s.id).addEventListener("input", scheduleRender));
            document.querySelectorAll(".chip").forEach(chip => {
              chip.addEventListener("click", () => {
                document.querySelectorAll(".chip").forEach(c => c.classList.remove("active"));
                chip.classList.add("active");
                Object.entries(presets[chip.dataset.preset]).forEach(([k, v]) => document.getElementById(k).value = v);
                scheduleRender();
              });
            });
            document.getElementById("btnReset").addEventListener("click", () => {
              document.querySelectorAll(".chip").forEach(c => c.classList.remove("active"));
              document.querySelector('.chip[data-preset="natural"]').classList.add("active");
              Object.entries(presets.natural).forEach(([k, v]) => document.getElementById(k).value = v);
              scheduleRender();
            });
            document.getElementById("photoInput").addEventListener("change", (e) => {
              const file = e.target.files[0];
              if (!file) return;
              const reader = new FileReader();
              reader.onload = (ev) => {
                const img = new Image();
                img.onload = () => {
                  const maxW = 1200;
                  let tw = img.width, th = img.height;
                  if (tw > maxW) { th = Math.round(th * (maxW / tw)); tw = maxW; }
                  origCanvas.width = tw; origCanvas.height = th;
                  origCtx.drawImage(img, 0, 0, tw, th);
                  beforeImg.src = origCanvas.toDataURL("image/jpeg", 0.92);
                  beforeImg.onload = () => {
                    hasImage = true;
                    document.getElementById("placeholder").style.display = "none";
                    document.getElementById("compareWrap").style.display = "block";
                    document.getElementById("baBar").style.display = "block";
                    document.getElementById("btnSave").disabled = false;
                    afterOverlay.style.width = "100%"; baSlider.value = 100;
                    document.getElementById("baPct").textContent = "100%";
                    renderRetouch();
                  };
                };
                img.src = ev.target.result;
              };
              reader.readAsDataURL(file);
            });
            document.getElementById("btnSave").addEventListener("click", () => {
              if (!hasImage) return;
              const link = document.createElement("a");
              link.download = "J_DILAN_RETOUCH_" + Date.now() + ".jpg";
              link.href = canvas.toDataURL("image/jpeg", 0.95);
              link.click();
              document.getElementById("status").textContent = "Saving to gallery...";
            });
            updateLabels();
          </script>
          </body>
          </html>
          EOF

          gradle assembleDebug --stacktrace

      - name: Upload APK Artifact
        uses: actions/upload-artifact@v4
        with:
          name: J-Dilan-Retouching-APK
          path: app/build/outputs/apk/debug/app-debug.apk
