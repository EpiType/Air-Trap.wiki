# User Manual

Welcome to the **R-Type** Player Guide!
This document covers installation, configuration, gameplay rules, and accessibility features.

---

## 1. Installation Guide

### 1.1 Prerequisites
Before building the project, ensure your system meets the following requirements:

* **OS:** Linux (Ubuntu 20.04+ recommended) or Windows 10/11.
* **Compiler:** GCC/Clang (Linux) or MSVC (Windows) supporting **C++20**.
* **Build System:** CMake (3.17+).
* **Package Manager:** Conan (or Vcpkg/CPM depending on your choice).

### 1.2 Build Instructions

The project uses CMake to automate the build process across platforms.

#### On Linux (Bash)
```bash
# 1. Clone the repository
git clone [https://github.com/](https://github.com/)[YOUR_REPO]/r-type.git
cd r-type

# 2. Create build directory
mkdir build && cd build

# 3. Install dependencies & Configure
conan install .. --build=missing
cmake .. -G "Unix Makefiles" -DCMAKE_BUILD_TYPE=Release

# 4. Compile
cmake --build .
```

#### On Windows (PowerShell)
```bash
# 1. Clone the repository
git clone [https://github.com/](https://github.com/)[YOUR_REPO]/r-type.git
cd r-type

# 2. Create build directory
mkdir build; cd build

# 3. Install dependencies & Configure
conan install .. --build=missing
cmake .. -G "Visual Studio 17 2022"

# 4. Compile
cmake --build . --config Release
```

**Note**: The executables (r-type_server and r-type_client) will be located in the bin/ folder or directly in the build/ folder depending on configuration.

## 2. How to Run
Since R-Type is a networked game, you must start the Server first, then connect one or more Clients.

### 2.1 Start the Server

The server manages the game loop and synchronization.

```bash
./r-type_server [Port]
# Example: ./r-type_server 4242
```

### 2.2 Start the Client(s)

Open a new terminal for each player.

```bash
Step 2: Start the Client(s)

Open a new terminal for each player.
```


## 3. Gameplay Guide

### 3.1 The Objective

You are a pilot of the R-9 Arrowhead. Your mission is to blast off into deep space and destroy the evil Bydo Empire.

- Survive: Dodge enemy fire and environmental hazards.

- Destroy: Shoot down waves of enemies to increase your score.

- Cooperate: Play with up to 4 friends to defeat the bosses!

### 3.2 Controls

Action | Keyboard (Default) | Controller (Xbox/PS)
-- | -- | --
Move Up | Arrow Up / Z | D-Pad Up / Left Stick Up
Move Down | Arrow Down / S | D-Pad Down / Left Stick Down
Move Left | Arrow Left / Q | D-Pad Left / Left Stick Left
Move Right | Arrow Right / D | D-Pad Right / Left Stick Right
Shoot | Space | A / Cross
Charge Shot | Hold Space | Hold A / Cross
Quit Game | Escape | Start / Options

The HUD displays your current score (Top Left) and Player Health (Top Right).

## 4. Accessibility Features
We believe gaming should be for everyone. Our R-Type engine includes specific features to assist players with disabilities.

### 4.1 Visual Accessibility

- **Colorblind Mode**: Distinct sprites and high-contrast pallets are used for projectiles to ensure visibility for Protanopia/Deuteranopia.

- **Scalable UI**: The HUD elements scale with resolution to remain readable.

### 4.2 Auditory Accessibility

- **Visual Cues**: Critical sound effects (like taking damage or charging weapons) are accompanied by visual flashes or sprite changes.

- **Volume Mixing**: Separate sliders for SFX and Music in the settings file.

### 4.3 Motor Accessibility

- **Key Remapping**: All controls can be reconfigured via the config/keys.cfg file (or In-Game Menu).

- **Input Tolerance**: The game supports a slight "Coyote Time" to make dodging more forgiving.

## 5. Troubleshooting

#### 5.1 Client cannot connect?

- Ensure the Server is running before the Client.

- Check that your firewall allows UDP traffic on the selected port.

#### 5.2 Graphic glitches?

- Ensure your GPU drivers are up to date.

- If on Linux, verify that libudev and openAL are correctly installed.
