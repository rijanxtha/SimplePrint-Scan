# SimplePrint-Scan
Minimal USB printing and scanning application for Canon PIXMA G2010 on Android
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

rootProject.name = "SimplePrintScan"
include(":app")
plugins {
    id("com.android.application") version "8.13.2" apply false
    id("org.jetbrains.kotlin.android") version "2.2.20" apply false
}
plugins {
    id("com.android.application")
    id("org.jetbrains.kotlin.android")
}

android {
    namespace = "com.rijan.simpleprintscan"
    compileSdk = 36

    defaultConfig {
        applicationId = "com.rijan.simpleprintscan"
        minSdk = 26
        targetSdk = 36
        versionCode = 1
        versionName = "1.0"
    }
}
<?xml version="1.0" encoding="utf-8"?>
<manifest xmlns:android="http://schemas.android.com/apk/res/android">

    <uses-feature
        android:name="android.hardware.usb.host"
        android:required="false" />

    <application
        android:allowBackup="false"
        android:label="SimplePrint Scan"
        android:theme="@android:style/Theme.Material.Light.NoActionBar">

        <activity
            android:name=".MainActivity"
            android:exported="true">

            <intent-filter>
                <action android:name="android.intent.action.MAIN" />
                <category android:name="android.intent.category.LAUNCHER" />
            </intent-filter>

        </activity>
    </application>
</manifest>
package com.rijan.simpleprintscan

import android.app.Activity
import android.os.Bundle
import android.graphics.Typeface
import android.view.Gravity
import android.widget.Button
import android.widget.LinearLayout
import android.widget.TextView
import android.widget.Toast

class MainActivity : Activity() {

    override fun onCreate(savedInstanceState: Bundle?) {
        super.onCreate(savedInstanceState)

        val layout = LinearLayout(this).apply {
            orientation = LinearLayout.VERTICAL
            gravity = Gravity.CENTER
            setPadding(32, 32, 32, 32)
        }

        val title = TextView(this).apply {
            text = "SimplePrint Scan"
            textSize = 28f
            setTypeface(null, Typeface.BOLD)
            gravity = Gravity.CENTER
        }

        val subtitle = TextView(this).apply {
            text = "Print and scan with your Canon G2010"
            textSize = 16f
            gravity = Gravity.CENTER
        }

        val printButton = Button(this).apply {
            text = "PRINT"
            textSize = 18f
            setOnClickListener {
                Toast.makeText(
                    this@MainActivity,
                    "Printing feature coming soon",
                    Toast.LENGTH_SHORT
                ).show()
            }
        }

        val scanButton = Button(this).apply {
            text = "SCAN"
            textSize = 18f
            setOnClickListener {
                Toast.makeText(
                    this@MainActivity,
                    "Scanning feature coming soon",
                    Toast.LENGTH_SHORT
                ).show()
            }
        }

        layout.addView(title)
        layout.addView(subtitle)

        layout.addView(printButton, LinearLayout.LayoutParams(
            LinearLayout.LayoutParams.MATCH_PARENT, 65
        ).apply { topMargin = 48 })

        layout.addView(scanButton, LinearLayout.LayoutParams(
            LinearLayout.LayoutParams.MATCH_PARENT, 65
        ).apply { topMargin = 20 })

        setContentView(layout)
    }
}
name: Build SimplePrint Scan

on:
  workflow_dispatch:
  push:
    branches:
      - main

jobs:
  build:
    runs-on: ubuntu-latest

    steps:
      - name: Checkout project
        uses: actions/checkout@v4

      - name: Set up Java
        uses: actions/setup-java@v4
        with:
          distribution: temurin
          java-version: 17

      - name: Set up Android SDK
        uses: android-actions/setup-android@v3

      - name: Install Android SDK 36
        run: sdkmanager "platforms;android-36" "build-tools;36.0.0"

      - name: Build APK
        uses: gradle/gradle-build-action@v3
        with:
          gradle-version: 8.13
          arguments: assembleDebug

      - name: Save APK
        uses: actions/upload-artifact@v4
        with:
          name: SimplePrint-Scan-APK
          path: app/build/outputs/apk/debug/*.apk
