# Space Dude 🚀

A modern Android game built with LibGDX and Kotlin, featuring a space-themed character navigating through obstacles in an endless runner style gameplay.

## 📱 Features

- **Space-Themed Gameplay**: Navigate your space character through obstacles
- **Modern Android Development**: Built with latest Android APIs and Kotlin
- **LibGDX Framework**: High-performance 2D game engine
- **Responsive Controls**: Touch-based character movement
- **Score System**: Track your progress and beat your high score
- **Beautiful Graphics**: Custom space-themed assets and backgrounds

## 🛠️ Technical Specifications

- **Platform**: Android (API 21+)
- **Language**: Kotlin 2.1.20
- **Game Engine**: LibGDX 1.13.1
- **Build System**: Gradle 8.11.1
- **Android Gradle Plugin**: 8.9.2
- **Target SDK**: Android 15 (API 35)
- **Min SDK**: Android 5.0 (API 21)

## 🎮 Gameplay

Space Dude is an endless runner game where you control a space character navigating through obstacles:

- **Tap to Fly**: Touch the screen to make your character move upward
- **Avoid Obstacles**: Navigate through space barriers without collision
- **Score Points**: Earn points for successfully passing obstacles
- **Game Over**: Collision with obstacles ends the game

## 🏗️ Project Structure

```
space-dude-android/
├── app/
│   ├── src/main/
│   │   ├── com/areohbe/spacedude/
│   │   │   ├── MainActivity.kt          # Main game activity
│   │   │   ├── SplashActivity.kt       # Splash screen
│   │   │   └── SpaceDude.kt            # Core game logic
│   │   ├── assets/                     # Game assets
│   │   │   ├── bg.png                  # Background
│   │   │   ├── spacedude.png           # Character sprite 1
│   │   │   ├── spacedude2.png         # Character sprite 2
│   │   │   ├── toptube.png             # Top obstacle
│   │   │   ├── bottomtube.png          # Bottom obstacle
│   │   │   └── gameover.png            # Game over screen
│   │   ├── res/                        # Android resources
│   │   └── AndroidManifest.xml
│   └── build.gradle
├── build.gradle
├── gradle.properties
└── README.md
```

## 🚀 Getting Started

### Prerequisites

- Android Studio Arctic Fox or later
- Android SDK with API 21+
- Java 17 or later
- Android device or emulator

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/areohbe/space-dude-android.git
   cd space-dude-android
   ```

2. **Open in Android Studio**
   - Launch Android Studio
   - Select "Open an existing project"
   - Navigate to the cloned directory

3. **Sync Project**
   - Android Studio will automatically sync Gradle files
   - Wait for the sync to complete

4. **Build and Run**
   - Connect an Android device or start an emulator
   - Click the "Run" button or use `Ctrl+R`

### Command Line Build

```bash
# Clean and build
./gradlew clean build

# Install on connected device
./gradlew installDebug

# Run tests
./gradlew test
```

## 🎨 Customization

### Adding New Assets

1. Place new images in `app/src/main/assets/`
2. Update the `SpaceDude.kt` file to load new textures
3. Modify game logic as needed

### Modifying Gameplay

The core game logic is in `SpaceDude.kt`:
- `create()`: Initialize game resources
- `render()`: Main game loop
- `startGame()`: Reset game state

### Changing App Appearance

- **App Name**: Edit `app/res/values/strings.xml`
- **Icons**: Replace files in `app/res/mipmap-*/`
- **Splash Screen**: Modify `app/res/layout/activity_splash.xml`

## 📦 Dependencies

### Core Dependencies
- **LibGDX**: `com.badlogicgames.gdx:gdx:1.13.1`
- **LibGDX Android**: `com.badlogicgames.gdx:gdx-backend-android:1.13.1`
- **LibGDX Box2D**: `com.badlogicgames.gdx:gdx-box2d:1.13.1`

### Android Dependencies
- **AndroidX Core**: `androidx.core:core-ktx:1.16.0`
- **AndroidX AppCompat**: `androidx.appcompat:appcompat:1.7.0`
- **AndroidX Activity**: `androidx.activity:activity-ktx:1.9.3`
- **ConstraintLayout**: `androidx.constraintlayout:constraintlayout:2.2.0`

### Development Tools
- **Android Navigator**: `com.github.kostasdrakonakis:android-navigator:1.2.6`
- **Kotlin**: `org.jetbrains.kotlin:kotlin-stdlib:2.1.20`

## 🔧 Configuration

### Build Configuration

The app is configured for modern Android development:

- **Namespace**: `com.areohbe.spacedude`
- **Application ID**: `com.areohbe.spacedude`
- **Version**: 1.0 (Version Code: 1)
- **Target SDK**: 35 (Android 15)
- **Min SDK**: 21 (Android 5.0)

### Performance Settings

- **Java Version**: 17
- **Kotlin JVM Target**: 17
- **ProGuard**: Disabled for debug builds
- **Multi-Architecture Support**: ARM, ARM64, x86, x86_64

## 🐛 Troubleshooting

### Common Issues

1. **Build Errors**
   - Ensure Android SDK is properly installed
   - Check that Java 17 is configured
   - Clean and rebuild: `./gradlew clean build`

2. **Asset Loading Issues**
   - Verify assets are in `app/src/main/assets/`
   - Check file names match code references
   - Ensure assets are not corrupted

3. **Device Compatibility**
   - Minimum Android 5.0 required
   - Test on different screen sizes
   - Check device has sufficient memory

## 🎯 Roadmap

- [ ] Add sound effects and background music
- [ ] Implement high score persistence
- [ ] Add different character skins
- [ ] Create power-ups and special abilities
- [ ] Add multiplayer support
- [ ] Implement achievements system

**Space Dude** - Navigate the cosmos, one tap at a time! 🌌✨