## settings.gradle.kts

```kotlin
pluginManagement {
    repositories { google(); mavenCentral(); gradlePluginPortal() }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories { google(); mavenCentral() }
}
rootProject.name = "SubPixelGlyphMatrix"
include(":app")
```

## build.gradle.kts

```kotlin
plugins {
    id("com.android.application") version "8.7.3" apply false
    id("org.jetbrains.kotlin.android") version "2.0.21" apply false
    id("org.jetbrains.kotlin.plugin.compose") version "2.0.21" apply false
}
```

## gradle.properties

```properties
org.gradle.jvmargs=-Xmx3072m -XX:MaxMetaspaceSize=768m -Dfile.encoding=UTF-8
org.gradle.daemon=false
android.useAndroidX=true
android.nonTransitiveRClass=true
kotlin.code.style=official
```

## app/build.gradle.kts

```kotlin
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
    id("org.jetbrains.kotlin.plugin.compose")
}

android {
    namespace = "com.subpixel.glyphmatrix"
    compileSdk = 35

    defaultConfig {
        applicationId = "com.subpixel.glyphmatrix"
        minSdk = 33
        targetSdk = 35
        versionCode = 1
        versionName = "1.0"
    }
    buildFeatures { compose = true }
    compileOptions {
        sourceCompatibility = JavaVersion.VERSION_17
        targetCompatibility = JavaVersion.VERSION_17
    }
    kotlinOptions { jvmTarget = "17" }
}

dependencies {
    implementation(platform("androidx.compose:compose-bom:2024.12.01"))
    implementation("androidx.compose.ui:ui")
    implementation("androidx.compose.foundation:foundation")
    implementation("androidx.compose.material3:material3")
    implementation("androidx.core:core-ktx:1.15.0")
    implementation("androidx.activity:activity-compose:1.9.3")
    implementation("androidx.lifecycle:lifecycle-runtime-compose:2.8.7")
}
```

## .github/workflows/build.yml

```yaml
name: Build APK

on:
  push:
    branches: [main]
  workflow_dispatch:

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v5

      - uses: actions/setup-java@v5
        with:
          distribution: temurin
          java-version: '17'

      - uses: gradle/actions/setup-gradle@v5
        with:
          gradle-version: '8.9'

      - name: Build debug APK
        run: >-
          gradle :app:assembleDebug --no-daemon --stacktrace
          -Dorg.gradle.jvmargs="-Xmx3072m -XX:MaxMetaspaceSize=768m -Dfile.encoding=UTF-8"

      - uses: actions/upload-artifact@v6
        with:
          name: app-debug
          path: app/build/outputs/apk/debug/app-debug.apk
          if-no-files-found: error
```

## app/src/main/AndroidManifest.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-feature android:name="android.software.live_wallpaper" android:required="true" />

    <application
        android:allowBackup="false"
        android:icon="@drawable/ic_glyph"
        android:label="@string/app_name"
        android:theme="@style/Theme.Glyph">

        <activity android:name=".MainActivity" android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <service
            android:name=".GlyphWallpaperService"
            android:exported="true"
            android:label="@string/app_name"
            android:permission="android.permission.BIND_WALLPAPER">
            <intent-filter>
                <action android:name="android.service.wallpaper.WallpaperService" />
            </intent-filter>
            <meta-data
                android:name="android.service.wallpaper"
                android:resource="@xml/glyph_wallpaper" />
        </service>

        <service
            android:name=".PulseNotificationService"
            android:exported="true"
            android:label="@string/app_name"
            android:permission="android.permission.BIND_NOTIFICATION_LISTENER_SERVICE">
            <intent-filter>
                <action android:name="android.service.notification.NotificationListenerService" />
            </intent-filter>
        </service>
    </application>
</manifest>
```

## app/src/main/res/xml/glyph_wallpaper.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<wallpaper xmlns:android="http://schemas.android.com/apk/res/android"
    android:description="@string/wallpaper_desc"
    android:thumbnail="@drawable/ic_glyph" />
```

## app/src/main/res/values/strings.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <string name="app_name">Glyph Matrix</string>
    <string name="wallpaper_desc">LED dot matrix with notification pulses</string>
</resources>
```

## app/src/main/res/values/themes.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<resources>
    <style name="Theme.Glyph" parent="android:Theme.Material.NoActionBar">
        <item name="android:windowBackground">@android:color/black</item>
    </style>
</resources>
```

## app/src/main/res/drawable/ic_glyph.xml

```xml
<?xml version="1.0" encoding="utf-8"?>
<vector xmlns:android="http://schemas.android.com/apk/res/android"
    android:width="48dp"
    android:height="48dp"
    android:viewportWidth="24"
    android:viewportHeight="24">
    <path android:fillColor="#000000" android:pathData="M0,0h24v24h-24z" />
    <path
        android:fillColor="#FFFFFF"
        android:pathData="M5,7a2,2 0,1 0,4 0a2,2 0,1 0,-4 0 M15,7a2,2 0,1 0,4 0a2,2 0,1 0,-4 0 M5,17a2,2 0,1 0,4 0a2,2 0,1 0,-4 0" />
    <path
        android:fillColor="#D71921"
        android:pathData="M15,17a2,2 0,1 0,4 0a2,2 0,1 0,-4 0" />
</vector>
```

## app/src/main/java/com/subpixel/glyphmatrix/GlyphConfig.kt

```kotlin
package com.subpixel.glyphmatrix

import android.content.Context
import android.content.SharedPreferences
import androidx.core.content.edit

const val ACTION_GLYPH_PULSE = "com.subpixel.glyphmatrix.ACTION_GLYPH_PULSE"
const val EXTRA_KIND = "kind"

enum class Palette(val label: String, val base: Int, val accent: Int) {
    MONO("Monochrome", 0xFFE6E6E6.toInt(), 0xFFFFFFFF.toInt()),
    RED("Nothing Red", 0xFFD71921.toInt(), 0xFFFF2D36.toInt()),
    AMBER("Amber CRT", 0xFFFFB000.toInt(), 0xFFFFC940.toInt()),
    STEALTH("Stealth OLED", 0xFF4A4A4A.toInt(), 0xFF8A8A8A.toInt())
}

enum class PulseKind {
    CALL, MESSAGE, DEFAULT;

    fun color(palette: Palette): Int = when (this) {
        CALL -> 0xFFFFFFFF.toInt()
        MESSAGE -> 0xFFD71921.toInt()
        DEFAULT -> palette.accent
    }
}

data class GlyphConfig(
    val density: Float = 36f,
    val bloom: Float = 0.8f,
    val sweep: Float = 0.6f,
    val idle: Float = 0.18f,
    val palette: Palette = Palette.MONO
) {
    fun save(prefs: SharedPreferences) = prefs.edit {
        putFloat("density", density)
        putFloat("bloom", bloom)
        putFloat("sweep", sweep)
        putFloat("idle", idle)
        putString("palette", palette.name)
    }

    companion object {
        fun prefs(context: Context): SharedPreferences =
            context.getSharedPreferences("glyph", Context.MODE_PRIVATE)

        fun load(prefs: SharedPreferences) = GlyphConfig(
            density = prefs.getFloat("density", 36f),
            bloom = prefs.getFloat("bloom", 0.8f),
            sweep = prefs.getFloat("sweep", 0.6f),
            idle = prefs.getFloat("idle", 0.18f),
            palette = Palette.entries.firstOrNull { it.name == prefs.getString("palette", null) }
                ?: Palette.MONO
        )
    }
}
```

## app/src/main/java/com/subpixel/glyphmatrix/GlyphShaders.kt

```kotlin
package com.subpixel.glyphmatrix

import android.graphics.Canvas
import android.graphics.Color
import android.graphics.Paint
import android.graphics.RuntimeShader
import android.os.SystemClock

const val GLYPH_AGSL = """
uniform float2 uResolution;
uniform float uTime;
uniform float2 uTouch;
uniform float uPulseProgress;
uniform float3 uPulseColor;
uniform float3 uBaseColor;
uniform float uDotDensity;
uniform float uBloom;
uniform float uSweepSpeed;
uniform float uIdleDim;

half4 main(float2 fragCoord) {
    // Slow grid drift spreads OLED wear
    float2 drift = float2(sin(uTime * 0.07), cos(uTime * 0.05)) * 3.0;
    float2 p = fragCoord + drift;
    float cell = uResolution.x / uDotDensity;
    float2 centre = (floor(p / cell) + 0.5) * cell;
    float2 uv = centre / uResolution;

    float band = (fract((uv.x + uv.y) * 0.5 - uTime * uSweepSpeed * 0.15) - 0.5) * 6.0;
    float sweep = exp(-band * band);

    float wave = 0.0;
    if (uPulseProgress >= 0.0) {
        float2 origin = uTouch.x >= 0.0 ? uTouch : float2(uResolution.x * 0.5, 0.0);
        float dist = length(centre - origin);
        float ring = (dist / length(uResolution) - uPulseProgress * 1.1) * 14.0;
        wave = exp(-ring * ring);
        if (uTouch.x < 0.0) {
            float diag = ((uv.x + uv.y) * 0.5 - uPulseProgress * 1.2) * 12.0;
            wave = max(wave, exp(-diag * diag) * 0.7);
        } else {
            wave = max(wave, exp(-dist / (cell * 3.0)));
        }
        wave *= 1.0 - uPulseProgress * uPulseProgress;
    }

    float radius = cell * 0.30;
    float r = length(p - centre);
    float core = 1.0 - smoothstep(radius - 1.0, radius + 1.0, r);
    float halo = exp(-max(r - radius, 0.0) * 8.0 / cell)
        * (1.0 - smoothstep(radius, cell * 0.5, r))
        * (1.0 - core);

    float3 light = uBaseColor * uIdleDim * (1.0 + 2.5 * sweep) + uPulseColor * wave * 1.5;
    float3 rgb = clamp(light * (core + halo * uBloom * 0.45), 0.0, 1.0);
    return half4(half3(rgb), 1.0);
}
"""

/** Shared by the wallpaper and the in-app preview so both render identically. */
class GlyphRenderer {
    private val agsl = RuntimeShader(GLYPH_AGSL)
    private val paint = Paint().apply { shader = agsl }
    private var pulseStart = -1L
    private var pulseColor = Color.WHITE
    private var originX = -1f
    private var originY = -1f

    /** A negative origin means a notification sweep rather than a touch ripple. */
    fun pulse(color: Int, x: Float = -1f, y: Float = -1f) {
        pulseStart = SystemClock.uptimeMillis()
        pulseColor = color
        originX = x
        originY = y
    }

    fun drag(color: Int, x: Float, y: Float, down: Boolean) {
        if (down || pulseStart < 0 || SystemClock.uptimeMillis() - pulseStart > 450) {
            pulse(color, x, y)
        } else {
            originX = x
            originY = y
        }
    }

    fun draw(canvas: Canvas, width: Float, height: Float, config: GlyphConfig) {
        val now = SystemClock.uptimeMillis()
        var progress = if (pulseStart < 0) -1f else (now - pulseStart) / 1400f
        if (progress >= 1f) {
            pulseStart = -1L
            progress = -1f
        }
        agsl.setFloatUniform("uResolution", width, height)
        agsl.setFloatUniform("uTime", (now % 3_600_000L) / 1000f)
        agsl.setFloatUniform("uTouch", originX, originY)
        agsl.setFloatUniform("uPulseProgress", progress)
        setRgb("uPulseColor", pulseColor)
        setRgb("uBaseColor", config.palette.base)
        agsl.setFloatUniform("uDotDensity", config.density)
        agsl.setFloatUniform("uBloom", config.bloom)
        agsl.setFloatUniform("uSweepSpeed", config.sweep)
        agsl.setFloatUniform("uIdleDim", config.idle)
        canvas.drawRect(0f, 0f, width, height, paint)
    }

    private fun setRgb(name: String, c: Int) = agsl.setFloatUniform(
        name, Color.red(c) / 255f, Color.green(c) / 255f, Color.blue(c) / 255f
    )
}
```

## app/src/main/java/com/subpixel/glyphmatrix/GlyphWallpaperService.kt

```kotlin
package com.subpixel.glyphmatrix

import android.content.BroadcastReceiver
import android.content.Context
import android.content.Intent
import android.content.IntentFilter
import android.content.SharedPreferences
import android.graphics.Canvas
import android.service.wallpaper.WallpaperService
import android.view.Choreographer
import android.view.MotionEvent
import android.view.Surface
import android.view.SurfaceHolder
import androidx.core.content.ContextCompat

class GlyphWallpaperService : WallpaperService() {

    override fun onCreateEngine(): Engine = GlyphEngine()

    private inner class GlyphEngine :
        Engine(),
        Choreographer.FrameCallback,
        SharedPreferences.OnSharedPreferenceChangeListener {

        private val renderer = GlyphRenderer()
        private val choreographer = Choreographer.getInstance()
        private val prefs = GlyphConfig.prefs(this@GlyphWallpaperService)
        private var config = GlyphConfig.load(prefs)
        private var running = false
        private var pending: PulseKind? = null

        private val receiver = object : BroadcastReceiver() {
            override fun onReceive(context: Context, intent: Intent) {
                val name = intent.getStringExtra(EXTRA_KIND)
                val kind = PulseKind.entries.firstOrNull { it.name == name } ?: PulseKind.DEFAULT
                // Hidden: remember it and play it when the wallpaper returns
                if (running) renderer.pulse(kind.color(config.palette)) else pending = kind
            }
        }

        override fun onCreate(surfaceHolder: SurfaceHolder) {
            super.onCreate(surfaceHolder)
            setTouchEventsEnabled(true)
            prefs.registerOnSharedPreferenceChangeListener(this)
            ContextCompat.registerReceiver(
                this@GlyphWallpaperService,
                receiver,
                IntentFilter(ACTION_GLYPH_PULSE),
                ContextCompat.RECEIVER_NOT_EXPORTED
            )
        }

        override fun onSurfaceChanged(holder: SurfaceHolder, format: Int, width: Int, height: Int) {
            super.onSurfaceChanged(holder, format, width, height)
            holder.surface.setFrameRate(120f, Surface.FRAME_RATE_COMPATIBILITY_DEFAULT)
            if (isVisible) start()
        }

        override fun onVisibilityChanged(visible: Boolean) {
            if (visible) {
                config = GlyphConfig.load(prefs)
                pending?.let { renderer.pulse(it.color(config.palette)) }
                pending = null
                start()
            } else {
                stop()
            }
        }

        override fun onSurfaceDestroyed(holder: SurfaceHolder) {
            stop()
            super.onSurfaceDestroyed(holder)
        }

        override fun onDestroy() {
            stop()
            unregisterReceiver(receiver)
            prefs.unregisterOnSharedPreferenceChangeListener(this)
            super.onDestroy()
        }

        override fun onTouchEvent(event: MotionEvent) {
            val color = config.palette.accent
            when (event.actionMasked) {
                MotionEvent.ACTION_DOWN -> renderer.drag(color, event.x, event.y, true)
                MotionEvent.ACTION_MOVE -> renderer.drag(color, event.x, event.y, false)
            }
        }

        override fun onSharedPreferenceChanged(p: SharedPreferences?, key: String?) {
            config = GlyphConfig.load(prefs)
        }

        private fun start() {
            if (running) return
            running = true
            choreographer.postFrameCallback(this)
        }

        private fun stop() {
            running = false
            choreographer.removeFrameCallback(this)
        }

        override fun doFrame(frameTimeNanos: Long) {
            if (!running) return
            choreographer.postFrameCallback(this)
            val holder = surfaceHolder
            if (!holder.surface.isValid) return
            val canvas: Canvas = (try {
                holder.lockHardwareCanvas()
            } catch (e: IllegalStateException) {
                null
            }) ?: return
            try {
                renderer.draw(canvas, canvas.width.toFloat(), canvas.height.toFloat(), config)
            } finally {
                holder.unlockCanvasAndPost(canvas)
            }
        }
    }
}
```

## app/src/main/java/com/subpixel/glyphmatrix/PulseNotificationService.kt

```kotlin
package com.subpixel.glyphmatrix

import android.app.Notification
import android.app.NotificationManager
import android.content.Intent
import android.os.SystemClock
import android.service.notification.NotificationListenerService
import android.service.notification.StatusBarNotification

/** Reads only category, flags and importance. Never touches notification text. */
class PulseNotificationService : NotificationListenerService() {
    private var lastPulse = 0L

    override fun onNotificationPosted(sbn: StatusBarNotification) {
        if (sbn.packageName == packageName) return
        val n = sbn.notification
        val isCall = n.category == Notification.CATEGORY_CALL
        // Incoming calls are "ongoing", so they are the one exception
        if (sbn.isOngoing && !isCall) return
        if (n.flags and Notification.FLAG_GROUP_SUMMARY != 0) return

        val ranking = Ranking()
        if (!currentRanking.getRanking(sbn.key, ranking)) return
        if (ranking.importance < NotificationManager.IMPORTANCE_DEFAULT) return
        if (!ranking.matchesInterruptionFilter()) return

        val now = SystemClock.elapsedRealtime()
        if (now - lastPulse < 1500) return
        lastPulse = now

        val kind = when (n.category) {
            Notification.CATEGORY_CALL, Notification.CATEGORY_MISSED_CALL -> PulseKind.CALL
            Notification.CATEGORY_MESSAGE, Notification.CATEGORY_EMAIL -> PulseKind.MESSAGE
            else -> PulseKind.DEFAULT
        }
        sendBroadcast(
            Intent(ACTION_GLYPH_PULSE).setPackage(packageName).putExtra(EXTRA_KIND, kind.name)
        )
    }
}
```

## app/src/main/java/com/subpixel/glyphmatrix/MainActivity.kt

```kotlin
package com.subpixel.glyphmatrix

import android.graphics.Color
import android.os.Bundle
import androidx.activity.ComponentActivity
import androidx.activity.SystemBarStyle
import androidx.activity.compose.setContent
import androidx.activity.enableEdgeToEdge

class MainActivity : ComponentActivity() {
    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        enableEdgeToEdge(
            statusBarStyle = SystemBarStyle.dark(Color.TRANSPARENT),
            navigationBarStyle = SystemBarStyle.dark(Color.TRANSPARENT)
        )
        setContent { StudioScreen() }
    }
}
```

## app/src/main/java/com/subpixel/glyphmatrix/StudioScreen.kt

```kotlin
package com.subpixel.glyphmatrix

import android.app.WallpaperManager
import android.content.ComponentName
import android.content.Intent
import android.provider.Settings
import androidx.compose.foundation.Canvas
import androidx.compose.foundation.border
import androidx.compose.foundation.gestures.awaitEachGesture
import androidx.compose.foundation.gestures.awaitFirstDown
import androidx.compose.foundation.horizontalScroll
import androidx.compose.foundation.layout.*
import androidx.compose.foundation.rememberScrollState
import androidx.compose.foundation.shape.RoundedCornerShape
import androidx.compose.foundation.verticalScroll
import androidx.compose.material3.*
import androidx.compose.runtime.*
import androidx.compose.ui.Modifier
import androidx.compose.ui.draw.clip
import androidx.compose.ui.graphics.Color
import androidx.compose.ui.graphics.drawscope.drawIntoCanvas
import androidx.compose.ui.graphics.nativeCanvas
import androidx.compose.ui.input.pointer.pointerInput
import androidx.compose.ui.platform.LocalContext
import androidx.compose.ui.text.font.FontFamily
import androidx.compose.ui.text.font.FontWeight
import androidx.compose.ui.unit.dp
import androidx.compose.ui.unit.sp
import androidx.core.app.NotificationManagerCompat
import androidx.lifecycle.compose.LifecycleResumeEffect

private val Red = Color(0xFFD71921)
private val Line = Color(0xFF2A2A2A)

private val Colors = darkColorScheme(
    primary = Color.White,
    onPrimary = Color.Black,
    secondaryContainer = Red,
    onSecondaryContainer = Color.White,
    background = Color.Black,
    surface = Color.Black
)

@OptIn(ExperimentalMaterial3Api::class)
@Composable
fun StudioScreen() {
    val context = LocalContext.current
    val prefs = remember { GlyphConfig.prefs(context) }
    var config by remember { mutableStateOf(GlyphConfig.load(prefs)) }
    val preview = remember { GlyphRenderer() }
    var frame by remember { mutableLongStateOf(0L) }
    var testCount by remember { mutableIntStateOf(0) }
    var hasAccess by remember { mutableStateOf(false) }
    var isActive by remember { mutableStateOf(false) }

    fun update(next: GlyphConfig) {
        config = next
        next.save(prefs)
    }

    LaunchedEffect(Unit) { while (true) withFrameNanos { frame = it } }

    LifecycleResumeEffect(Unit) {
        hasAccess = NotificationManagerCompat.getEnabledListenerPackages(context)
            .contains(context.packageName)
        isActive = WallpaperManager.getInstance(context)
            .wallpaperInfo?.packageName == context.packageName
        onPauseOrDispose { }
    }

    MaterialTheme(colorScheme = Colors) {
        Surface(Modifier.fillMaxSize(), color = Color.Black, contentColor = Color.White) {
            Column(
                Modifier.safeDrawingPadding().padding(16.dp),
                verticalArrangement = Arrangement.spacedBy(12.dp)
            ) {
                Text(
                    "Glyph Matrix",
                    fontSize = 28.sp,
                    fontWeight = FontWeight.Black,
                    fontFamily = FontFamily.Monospace
                )

                Canvas(
                    Modifier
                        .fillMaxWidth()
                        .height(240.dp)
                        .border(1.dp, Line, RoundedCornerShape(20.dp))
                        .clip(RoundedCornerShape(20.dp))
                        .pointerInput(Unit) {
                            awaitEachGesture {
                                val down = awaitFirstDown()
                                preview.drag(config.palette.accent, down.position.x, down.position.y, true)
                                do {
                                    val change = awaitPointerEvent().changes.first()
                                    preview.drag(config.palette.accent, change.position.x, change.position.y, false)
                                    change.consume()
                                } while (change.pressed)
                            }
                        }
                ) {
                    // Reading frame here redraws the preview every display frame
                    if (frame >= 0L) drawIntoCanvas {
                        preview.draw(it.nativeCanvas, size.width, size.height, config)
                    }
                }

                Button(
                    onClick = {
                        val kind = PulseKind.entries[testCount++ % PulseKind.entries.size]
                        preview.pulse(kind.color(config.palette))
                        context.sendBroadcast(
                            Intent(ACTION_GLYPH_PULSE)
                                .setPackage(context.packageName)
                                .putExtra(EXTRA_KIND, kind.name)
                        )
                    },
                    modifier = Modifier.fillMaxWidth(),
                    colors = ButtonDefaults.buttonColors(containerColor = Red, contentColor = Color.White)
                ) { Text("Trigger test pulse") }

                Column(
                    Modifier.weight(1f).verticalScroll(rememberScrollState()),
                    verticalArrangement = Arrangement.spacedBy(12.dp)
                ) {
                    Row(
                        Modifier.horizontalScroll(rememberScrollState()),
                        horizontalArrangement = Arrangement.spacedBy(8.dp)
                    ) {
                        Palette.entries.forEach { palette ->
                            FilterChip(
                                selected = config.palette == palette,
                                onClick = { update(config.copy(palette = palette)) },
                                label = { Text(palette.label) }
                            )
                        }
                    }

                    Control("Dot density", config.density, 20f..60f) { update(config.copy(density = it)) }
                    Control("Bloom intensity", config.bloom, 0f..1.5f) { update(config.copy(bloom = it)) }
                    Control("Sweep speed", config.sweep, 0f..2f) { update(config.copy(sweep = it)) }
                    Control("Idle brightness", config.idle, 0f..0.5f) { update(config.copy(idle = it)) }

                    StatusCard(
                        status = if (hasAccess) "Notification access granted" else "Notification access is off",
                        ok = hasAccess,
                        action = "Open notification access"
                    ) {
                        context.startActivity(Intent(Settings.ACTION_NOTIFICATION_LISTENER_SETTINGS))
                    }

                    StatusCard(
                        status = if (isActive) "Live wallpaper is active" else "Live wallpaper is not set",
                        ok = isActive,
                        action = "Preview and set wallpaper"
                    ) {
                        context.startActivity(
                            Intent(WallpaperManager.ACTION_CHANGE_LIVE_WALLPAPER).putExtra(
                                WallpaperManager.EXTRA_LIVE_WALLPAPER_COMPONENT,
                                ComponentName(context, GlyphWallpaperService::class.java)
                            )
                        )
                    }
                }
            }
        }
    }
}

@Composable
private fun Control(
    label: String,
    value: Float,
    range: ClosedFloatingPointRange<Float>,
    onChange: (Float) -> Unit
) {
    Column {
        Text("$label: ${"%.2f".format(value)}", fontSize = 14.sp)
        Slider(value = value, onValueChange = onChange, valueRange = range)
    }
}

@Composable
private fun StatusCard(status: String, ok: Boolean, action: String, onClick: () -> Unit) {
    Column(
        Modifier
            .fillMaxWidth()
            .border(1.dp, if (ok) Line else Red, RoundedCornerShape(12.dp))
            .padding(16.dp),
        verticalArrangement = Arrangement.spacedBy(8.dp)
    ) {
        Text(status)
        OutlinedButton(onClick = onClick) { Text(action) }
    }
}
```
