

---

## 📋 Comando completo (copie tudo)

```bash
# 1. Criar estrutura
mkdir -p PandaXIT/app/src/main/java/com/panda/ffit
mkdir -p PandaXIT/app/src/main/res/layout
mkdir -p PandaXIT/app/src/main/res/values
mkdir -p PandaXIT/app/src/main/res/mipmap-hdpi

# 2. Criar settings.gradle
cat > PandaXIT/settings.gradle << 'EOF'
pluginManagement {
    repositories {
        google()
        mavenCentral()
        gradlePluginPortal()
    }
}
dependencyResolutionManagement {
    repositoriesMode.set(RepositoriesMode.FAIL_ON_PROJECT_REPOS)
    repositories {
        google()
        mavenCentral()
    }
}
rootProject.name = "PandaXIT"
include ':app'
EOF

# 3. Criar build.gradle (raiz)
cat > PandaXIT/build.gradle << 'EOF'
plugins {
    id 'com.android.application' version '8.1.0' apply false
    id 'org.jetbrains.kotlin.android' version '1.9.0' apply false
}
EOF

# 4. Criar gradle.properties
cat > PandaXIT/gradle.properties << 'EOF'
org.gradle.jvmargs=-Xmx2048m
android.useAndroidX=true
kotlin.code.style=official
EOF

# 5. Criar app/build.gradle
cat > PandaXIT/app/build.gradle << 'EOF'
plugins {
    id 'com.android.application'
    id 'org.jetbrains.kotlin.android'
}

android {
    namespace 'com.panda.ffit'
    compileSdk 33

    defaultConfig {
        applicationId "com.panda.ffit"
        minSdk 26
        targetSdk 33
        versionCode 1
        versionName "1.0"
    }

    buildTypes {
        release {
            minifyEnabled false
        }
    }
    compileOptions {
        sourceCompatibility JavaVersion.VERSION_17
        targetCompatibility JavaVersion.VERSION_17
    }
    kotlinOptions {
        jvmTarget = '17'
    }
}

dependencies {
    implementation 'androidx.appcompat:appcompat:1.6.1'
    implementation 'com.google.android.material:material:1.9.0'
    implementation 'androidx.constraintlayout:constraintlayout:2.1.4'
}
EOF

# 6. Criar AndroidManifest.xml
cat > PandaXIT/app/src/main/AndroidManifest.xml << 'EOF'
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android"
    package="com.panda.ffit">

    <uses-permission android:name="android.permission.SYSTEM_ALERT_WINDOW" />
    <uses-permission android:name="android.permission.FOREGROUND_SERVICE" />
    <uses-permission android:name="android.permission.INTERNET" />

    <application
        android:allowBackup="true"
        android:label="@string/app_name"
        android:icon="@mipmap/ic_launcher"
        android:theme="@style/Theme.AppCompat.NoActionBar">

        <activity
            android:name=".MainActivity"
            android:exported="true">
            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>
        </activity>

        <service
            android:name=".FloatingPanel"
            android:exported="false" />
    </application>
</manifest>
EOF

# 7. Criar strings.xml
cat > PandaXIT/app/src/main/res/values/strings.xml << 'EOF'
<resources>
    <string name="app_name">Panda XIT</string>
</resources>
EOF

# 8. Criar colors.xml
cat > PandaXIT/app/src/main/res/values/colors.xml << 'EOF'
<resources>
    <color name="bg_dark">#1a1a2e</color>
    <color name="accent">#ff4500</color>
    <color name="green">#00ff88</color>
    <color name="gray">#666666</color>
</resources>
EOF

# 9. Criar activity_main.xml
cat > PandaXIT/app/src/main/res/layout/activity_main.xml << 'EOF'
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="match_parent"
    android:layout_height="match_parent"
    android:orientation="vertical"
    android:background="#1a1a2e"
    android:padding="24dp">

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Panda XIT"
        android:textSize="32sp"
        android:textColor="#ff4500"
        android:textStyle="bold"
        android:layout_marginBottom="8dp"/>

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="Free Fire v1.60.1"
        android:textSize="16sp"
        android:textColor="#888888"
        android:layout_marginBottom="32dp"/>

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="1. Permitir janelas sobre outras apps"
        android:textSize="14sp"
        android:textColor="#aaaaaa"
        android:layout_marginBottom="12dp"/>

    <Button
        android:id="@+id/btnPermission"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Dar Permissão"
        android:backgroundTint="#ff4500"
        android:textColor="#ffffff"
        android:padding="16dp"/>

    <View android:layout_width="match_parent" android:layout_height="24dp"/>

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="2. Iniciar Shizuku"
        android:textSize="14sp"
        android:textColor="#aaaaaa"
        android:layout_marginBottom="12dp"/>

    <Button
        android:id="@+id/btnShizuku"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Iniciar Shizuku"
        android:backgroundTint="#444444"
        android:textColor="#ffffff"
        android:padding="16dp"/>

    <View android:layout_width="match_parent" android:layout_height="24dp"/>

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="3. Abrir o jogo e entrar numa partida"
        android:textSize="14sp"
        android:textColor="#aaaaaa"
        android:layout_marginBottom="12dp"/>

    <Button
        android:id="@+id/btnOpenGame"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Abrir Free Fire"
        android:backgroundTint="#333333"
        android:textColor="#ffffff"
        android:padding="16dp"/>

    <View android:layout_width="match_parent" android:layout_height="24dp"/>

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="4. Painel Flutuante"
        android:textSize="14sp"
        android:textColor="#aaaaaa"
        android:layout_marginBottom="12dp"/>

    <Button
        android:id="@+id/btnPanel"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="🎮 Abrir Painel"
        android:backgroundTint="#00cc66"
        android:textColor="#ffffff"
        android:textSize="18sp"
        android:padding="20dp"
        android:layout_marginTop="8dp"/>

</LinearLayout>
EOF

# 10. Criar panel_floating.xml
cat > PandaXIT/app/src/main/res/layout/panel_floating.xml << 'EOF'
<?xml version="1.0" encoding="utf-8"?>
<LinearLayout xmlns:android="http://schemas.android.com/apk/res/android"
    android:layout_width="300dp"
    android:layout_height="wrap_content"
    android:orientation="vertical"
    android:background="#cc1a1a2e"
    android:padding="16dp"
    android:layout_margin="10dp">

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal"
        android:gravity="center_vertical"
        android:layout_marginBottom="12dp">

        <TextView
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="🎮 Panda XIT 1.60.1"
            android:textSize="16sp"
            android:textColor="#ff4500"
            android:textStyle="bold"/>

        <ImageButton
            android:id="@+id/btnMinimize"
            android:layout_width="32dp"
            android:layout_height="32dp"
            android:background="#333"
            android:src="@android:drawable/ic_menu_close_clear_cancel"
            android:contentDescription="Fechar"/>
    </LinearLayout>

    <Button
        android:id="@+id/btnMaster"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="⚡ LIGAR TUDO"
        android:backgroundTint="#ff4500"
        android:textColor="#ffffff"
        android:textSize="18sp"
        android:textStyle="bold"
        android:padding="14dp"
        android:layout_marginBottom="16dp"/>

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="FUNÇÕES"
        android:textSize="12sp"
        android:textColor="#666666"
        android:layout_marginBottom="8dp"/>

    <Switch
        android:id="@+id/swRecoilPistol"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="No Recoil Pistolas"
        android:textColor="#e0e0e0"
        android:textSize="14sp"
        android:padding="6dp"/>

    <Switch
        android:id="@+id/swRecoilSMG"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="No Recoil SMG/AR"
        android:textColor="#e0e0e0"
        android:textSize="14sp"
        android:padding="6dp"/>

    <Switch
        android:id="@+id/swHeadshotGlow"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="No Headshot Glow"
        android:textColor="#e0e0e0"
        android:textSize="14sp"
        android:padding="6dp"/>

    <Switch
        android:id="@+id/swCenterAim"
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:text="Mira Central"
        android:textColor="#e0e0e0"
        android:textSize="14sp"
        android:padding="6dp"/>

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="AJUSTES"
        android:textSize="12sp"
        android:textColor="#666666"
        android:layout_marginTop="12dp"
        android:layout_marginBottom="8dp"/>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">
        <TextView
            android:id="@+id/tvADS"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="ADS: 1.85"
            android:textColor="#00ff88"
            android:textSize="13sp"
            android:layout_weight="1"/>
        <SeekBar
            android:id="@+id/sbADS"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="2"
            android:max="150"
            android:progress="85"/>
    </LinearLayout>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">
        <TextView
            android:id="@+id/tvGyro"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Gyro: 0.32"
            android:textColor="#00ff88"
            android:textSize="13sp"
            android:layout_weight="1"/>
        <SeekBar
            android:id="@+id/sbGyro"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="2"
            android:max="100"
            android:progress="32"/>
    </LinearLayout>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">
        <TextView
            android:id="@+id/tvFOV"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="FOV: 1.28"
            android:textColor="#00ff88"
            android:textSize="13sp"
            android:layout_weight="1"/>
        <SeekBar
            android:id="@+id/sbFOV"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="2"
            android:max="50"
            android:progress="28"/>
    </LinearLayout>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">
        <TextView
            android:id="@+id/tvSens"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:text="Sens: 1.40"
            android:textColor="#00ff88"
            android:textSize="13sp"
            android:layout_weight="1"/>
        <SeekBar
            android:id="@+id/sbSens"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="2"
            android:max="100"
            android:progress="40"/>
    </LinearLayout>

    <TextView
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:text="PRESETS"
        android:textSize="12sp"
        android:textColor="#666666"
        android:layout_marginTop="12dp"
        android:layout_marginBottom="8dp"/>

    <LinearLayout
        android:layout_width="match_parent"
        android:layout_height="wrap_content"
        android:orientation="horizontal">
        <Button
            android:id="@+id/btnClose"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="Close"
            android:backgroundTint="#444"
            android:textColor="#fff"
            android:textSize="12sp"
            android:padding="8dp"/>
        <Button
            android:id="@+id/btnRifle"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="Rifle"
            android:backgroundTint="#444"
            android:textColor="#fff"
            android:textSize="12sp"
            android:padding="8dp"/>
        <Button
            android:id="@+id/btnSniper"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="Sniper"
            android:backgroundTint="#444"
            android:textColor="#fff"
            android:textSize="12sp"
            android:padding="8dp"/>
        <Button
            android:id="@+id/btnOff"
            android:layout_width="0dp"
            android:layout_height="wrap_content"
            android:layout_weight="1"
            android:text="Off"
            android:backgroundTint="#cc3333"
            android:textColor="#fff"
            android:textSize="12sp"
            android:padding="8dp"/>
    </LinearLayout>

</LinearLayout>
EOF

# 11. Criar MainActivity.kt
cat > PandaXIT/app/src/main/java/com/panda/ffit/MainActivity.kt << 'EOF'
package com.panda.ffit

import android.content.Intent
import android.net.Uri
import android.os.Bundle
import android.provider.Settings
import android.widget.Button
import android.widget.Toast
import androidx.appcompat.app.AppCompatActivity

class MainActivity : AppCompatActivity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)
        setContentView(R.layout.activity_main)

        findViewById<Button>(R.id.btnPermission).setOnClickListener {
            if (!Settings.canDrawOverlays(this)) {
                startActivity(Intent(
                    Settings.ACTION_MANAGE_OVERLAY_PERMISSION,
                    Uri.parse("package:$packageName")
                ))
            } else {
                Toast.makeText(this, "Permissão OK! ✅", Toast.LENGTH_SHORT).show()
            }
        }

        findViewById<Button>(R.id.btnShizuku).setOnClickListener {
            try {
                val intent = Intent("moe.shizuku.client.gui.action.MAIN")
                intent.setPackage("moe.shizuku.client")
                startActivity(intent)
            } catch (e: Exception) {
                Toast.makeText(this, "Abra o Shizuku manualmente", Toast.LENGTH_SHORT).show()
            }
        }

        findViewById<Button>(R.id.btnOpenGame).setOnClickListener {
            try {
                val intent = packageManager.getLaunchIntentForPackage("xyz.memoriasdeumpanda.freefire")
                if (intent != null) {
                    startActivity(intent)
                } else {
                    Toast.makeText(this, "Jogo não encontrado!", Toast.LENGTH_SHORT).show()
                }
            } catch (e: Exception) {
                Toast.makeText(this, "Erro ao abrir jogo", Toast.LENGTH_SHORT).show()
            }
        }

        findViewById<Button>(R.id.btnPanel).setOnClickListener {
            if (!Settings.canDrawOverlays(this)) {
                Toast.makeText(this, "De a permissão primeiro!", Toast.LENGTH_SHORT).show()
                return@setOnClickListener
            }
            startService(Intent(this, FloatingPanel::class.java))
            Toast.makeText(this, "Painel aberto! 🎮", Toast.LENGTH_SHORT).show()
        }
    }
}
EOF

# 12. Criar FloatingPanel.kt
cat > PandaXIT/app/src/main/java/com/panda/ffit/FloatingPanel.kt << 'EOF'
package com.panda.ffit

import android.app.Service
import android.content.Intent
import android.graphics.PixelFormat
import android.os.IBinder
import android.view.*
import android.widget.*
import kotlin.math.roundToInt

class FloatingPanel : Service() {

    private lateinit var layout: LinearLayout
    private lateinit var params: WindowManager.LayoutParams
    private var windowManager: WindowManager? = null
    private var isPanelVisible = false

    private var recoilPistol = false
    private var recoilSMG = false
    private var headshotGlow = false
    private var centerAim = false
    private var adsValue = 1.85f
    private var gyroValue = 0.32f
    private var fovValue = 1.28f
    private var sensValue = 1.40f

    companion object {
        const val PKG = "xyz.memoriasdeumpanda.freefire"
    }

    override fun onCreate() {
        super.onCreate()
        windowManager = getSystemService(WINDOW_SERVICE) as WindowManager
    }

    override fun onStartCommand(intent: Intent?, flags: Int, startId: Int): Int {
        if (!isPanelVisible) showPanel()
        return START_STICKY
    }

    private fun showPanel() {
        layout = LayoutInflater.from(this).inflate(R.layout.panel_floating, null) as LinearLayout

        params = WindowManager.LayoutParams(
            WindowManager.LayoutParams.WRAP_CONTENT,
            WindowManager.LayoutParams.WRAP_CONTENT,
            WindowManager.LayoutParams.TYPE_APPLICATION_OVERLAY,
            WindowManager.LayoutParams.FLAG_NOT_FOCUSABLE,
            PixelFormat.TRANSLUCENT
        ).apply {
            gravity = Gravity.TOP or Gravity.START
            x = 20
            y = 200
        }

        setupButtons()
        setupSliders()
        setupDrag()

        windowManager?.addView(layout, params)
        isPanelVisible = true
    }

    private fun setupButtons() {
        layout.findViewById<Button>(R.id.btnMaster).setOnClickListener {
            if (!recoilPistol && !recoilSMG && !headshotGlow && !centerAim) {
                recoilPistol = true; recoilSMG = true
                headshotGlow = true; centerAim = true
                adsValue = 1.85f; gyroValue = 0.32f
                fovValue = 1.28f; sensValue = 1.40f
            } else {
                recoilPistol = false; recoilSMG = false
                headshotGlow = false; centerAim = false
                adsValue = 1.0f; gyroValue = 1.0f
                fovValue = 1.0f; sensValue = 1.0f
            }
            updateUI()
            applyAll()
        }

        layout.findViewById<Switch>(R.id.swRecoilPistol).setOnCheckedChangeListener { _, checked ->
            recoilPistol = checked
            applyHook(0x4A2F18, checked)
        }
        layout.findViewById<Switch>(R.id.swRecoilSMG).setOnCheckedChangeListener { _, checked ->
            recoilSMG = checked
            applyHook(0x4A2F50, checked)
        }
        layout.findViewById<Switch>(R.id.swHeadshotGlow).setOnCheckedChangeListener { _, checked ->
            headshotGlow = checked
            applyHook(0x51C920, checked)
        }
        layout.findViewById<Switch>(R.id.swCenterAim).setOnCheckedChangeListener { _, checked ->
            centerAim = checked
            applyHook(0x4D0A10, checked)
        }

        layout.findViewById<Button>(R.id.btnClose).setOnClickListener {
            recoilPistol = true; recoilSMG = true
            headshotGlow = true; centerAim = true
            adsValue = 1.85f; gyroValue = 0.32f
            fovValue = 1.20f; sensValue = 1.50f
            updateUI(); applyAll()
        }
        layout.findViewById<Button>(R.id.btnRifle).setOnClickListener {
            recoilPistol = false; recoilSMG = true
            headshotGlow = false; centerAim = false
            adsValue = 1.60f; gyroValue = 0.50f
            fovValue = 1.35f; sensValue = 1.20f
            updateUI(); applyAll()
        }
        layout.findViewById<Button>(R.id.btnSniper).setOnClickListener {
            recoilPistol = false; recoilSMG = false
            headshotGlow = false; centerAim = false
            adsValue = 1.30f; gyroValue = 0.70f
            fovValue = 1.45f; sensValue = 1.00f
            updateUI(); applyAll()
        }
        layout.findViewById<Button>(R.id.btnOff).setOnClickListener {
            recoilPistol = false; recoilSMG = false
            headshotGlow = false; centerAim = false
            adsValue = 1.0f; gyroValue = 1.0f
            fovValue = 1.0f; sensValue = 1.0f
            updateUI(); applyAll()
        }

        layout.findViewById<ImageButton>(R.id.btnMinimize).setOnClickListener {
            hidePanel()
        }
    }

    private fun setupSliders() {
        layout.findViewById<SeekBar>(R.id.sbADS).setOnSeekBarChangeListener(object : SeekBar.OnSeekBarChangeListener {
            override fun onProgressChanged(sb: SeekBar?, p: Int, fromUser: Boolean) {
                adsValue = (100 + p) / 100f
                layout.findViewById<TextView>(R.id.tvADS).text = "ADS: ${adsValue}"
                applyFloat(0x3B8C40, adsValue)
            }
            override fun onStartTrackingTouch(sb: SeekBar?) {}
            override fun onStopTrackingTouch(sb: SeekBar?) {}
        })

        layout.findViewById<SeekBar>(R.id.sbGyro).setOnSeekBarChangeListener(object : SeekBar.OnSeekBarChangeListener {
            override fun onProgressChanged(sb: SeekBar?, p: Int, fromUser: Boolean) {
                gyroValue = p / 100f
                layout.findViewById<TextView>(R.id.tvGyro).text = "Gyro: $gyroValue"
                applyFloat(0x3B8C50, gyroValue)
            }
            override fun onStartTrackingTouch(sb: SeekBar?) {}
            override fun onStopTrackingTouch(sb: SeekBar?) {}
        })

        layout.findViewById<SeekBar>(R.id.sbFOV).setOnSeekBarChangeListener(object : SeekBar.OnSeekBarChangeListener {
            override fun onProgressChanged(sb: SeekBar?, p: Int, fromUser: Boolean) {
                fovValue = (100 + p) / 100f
                layout.findViewById<TextView>(R.id.tvFOV).text = "FOV: $fovValue"
                applyFloat(0x2F1A00, fovValue)
            }
            override fun onStartTrackingTouch(sb: SeekBar?) {}
            override fun onStopTrackingTouch(sb: SeekBar?) {}
        })

        layout.findViewById<SeekBar>(R.id.sbSens).setOnSeekBarChangeListener(object : SeekBar.OnSeekBarChangeListener {
            override fun onProgressChanged(sb: SeekBar?, p: Int, fromUser: Boolean) {
                sensValue = (100
