# Installing Ghidra 12.2 with OpenJDK 25 on Kali Linux

A step-by-step guide to manually installing **OpenJDK 25** and the **Ghidra 12.2 Software Reverse Engineering Framework** on Kali Linux.

Ghidra 12.2 requires a 64-bit installation of **JDK 25+**. Because Kali Linux often ships with older or mismatched Java binaries (such as Java 11 for `javac`), manually installing OpenJDK 25 and configuring both the runtime and compiler ensures a clean, conflict-free environment.

---

## Table of Contents
- [Prerequisites](#prerequisites)
- [Part 1: Install and Configure OpenJDK 25](#part-1-install-and-configure-openjdk-25)
- [Part 2: Install and Launch Ghidra 12.2](#part-2-install-and-launch-ghidra-122)
- [Part 3: Create a Desktop Menu Shortcut](#part-3-create-a-desktop-menu-shortcut)
- [Part 4: Installing Ghidra Extensions](#part-4-installing-ghidra-extensions)
- [Part 5: Updating or Uninstalling Ghidra](#part-5-updating-or-uninstalling-ghidra)
- [Part 6: Performance Tuning & Troubleshooting](#part-6-performance-tuning--troubleshooting)
- [Disclaimers](#disclaimers)
- [References](#references)

---

## Prerequisites

Ensure you have downloaded the following archives into your working directory:
- **OpenJDK 25 (64-bit Linux HotSpot):** `OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz` https://adoptium.net/download?link=https%3A%2F%2Fgithub.com%2Fadoptium%2Ftemurin25-binaries%2Freleases%2Fdownload%2Fjdk-25.0.5.1%252B2%2FOpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz&vendor=Adoptium&checksum=760f91b22c3efc9bd1b64ff950598231be82928cc807e30691a0e7a2995a62c0 
- **Ghidra 12.2 Public Release:** `ghidra_12.2_PUBLIC_20261016.zip` https://github.com/NationalSecurityAgency/ghidra/releases/download/Ghidra_12.2_build/ghidra_12.2_PUBLIC_20261016.zip

---

## Part 1: Install and Configure OpenJDK 25

### 1. Extract OpenJDK 25
Create a dedicated directory under `/opt/java` and extract the JDK tarball:

```bash
sudo mkdir -p /opt/java
sudo tar -xzf OpenJDK25U-jdk_x64_linux_hotspot_25.0.5.1_2.tar.gz -C /opt/java/
```

Verify the exact extracted directory name (typically `jdk-25.0.5.1+2`):

```bash
ls /opt/java/
```

> [!NOTE]
> Replace `<JDK_FOLDER>` in the commands below with the exact folder name returned by `ls /opt/java/`.

![Selecting OpenJDK 25 via update-alternatives](screenshots/01-extract-OpenJDK-25.png)

### 2. Register `java` and `javac` with `update-alternatives`
Register both the Java runtime (`java`) and compiler (`javac`) with a high priority (`2000`) to override older pre-installed versions:

```bash
sudo update-alternatives --install /usr/bin/java java /opt/java/<JDK_FOLDER>/bin/java 2000
sudo update-alternatives --install /usr/bin/javac javac /opt/java/<JDK_FOLDER>/bin/javac 2000
```

Verify or manually select your new JDK as the system default:

```bash
sudo update-alternatives --config java
sudo update-alternatives --config javac
```

When prompted, enter the selection number corresponding to `/opt/java/<JDK_FOLDER>/bin/...` and press **Enter**.

![Selecting OpenJDK 25 via update-alternatives](screenshots/01-update-alternatives.png)
<!-- Replace with your screenshot showing the interactive update-alternatives selection prompt -->

### 3. Configure `JAVA_HOME`
Kali Linux uses Zsh (`~/.zshrc`) by default. Export `JAVA_HOME` and prepend its `bin` directory to your `PATH`:

```bash
echo 'export JAVA_HOME=/opt/java/<JDK_FOLDER>' >> ~/.zshrc
echo 'export PATH=$JAVA_HOME/bin:$PATH' >> ~/.zshrc
source ~/.zshrc
```

> [!TIP]
> If you are using **Bash** instead of Zsh, replace `~/.zshrc` with `~/.bashrc` in the commands above.

### 4. Verify the Java Installation
Confirm that both `java` and `javac` report matching `25.0.5.1` versions:

```bash
java -version
javac -version
```

![Verifying java -version and javac -version](screenshots/02-java-version-verify.png)
<!-- Replace with your screenshot confirming both java and javac output OpenJDK 25.0.5.1 -->

---

## Part 2: Install and Launch Ghidra 12.2

### 1. Extract Ghidra to `/opt`
Unzip the Ghidra archive directly into `/opt`:

```bash
sudo unzip ghidra_12.2_PUBLIC_20261016.zip -d /opt/
```

### 2. Create a System-Wide Terminal Symlink
Link `ghidraRun` to `/usr/local/bin/ghidra` so you can launch Ghidra from any directory:

```bash
sudo ln -s /opt/ghidra_12.2_PUBLIC/ghidraRun /usr/local/bin/ghidra
```

### 3. Launch Ghidra and Link the JDK
Start Ghidra from your terminal:

```bash
ghidra
```

If prompted to manually specify the JDK home directory on first launch:

```text
JDK 25+ (64-bit) could not be found and must be manually chosen!
Enter path to JDK home directory (ENTER for dialog):
```

Enter the **root path** to your extracted JDK directory (e.g., `/opt/java/jdk-25.0.5.1+2` — do **not** include `/bin`) and press **Enter**. Ghidra will store this path for all future launches.

![Ghidra JDK home directory prompt](screenshots/03-ghidra-jdk-prompt.png)
<!-- Replace with your screenshot showing the first-launch JDK path prompt in the terminal -->

Once initialized, the Ghidra Project Manager window will open:

![Ghidra 12.2 Project Manager Window](screenshots/04-ghidra-project-manager.png)
<!-- Replace with your screenshot of the Ghidra 12.2 main Project Manager UI -->

---

## Part 3: Create a Desktop Menu Shortcut

Creating a `.desktop` entry allows you to launch Ghidra directly from Kali's application menu under **Reverse Engineering** and **Development**.

### 1. Generate the `.desktop` File
Run the following block to create the desktop entry using Ghidra's built-in icon:

```bash
sudo tee /usr/share/applications/ghidra.desktop > /dev/null << 'EOF'
[Desktop Entry]
Name=Ghidra
Comment=Software Reverse Engineering Framework
Exec=/opt/ghidra_12.2_PUBLIC/ghidraRun
Icon=/opt/ghidra_12.2_PUBLIC/support/ghidra.ico
Terminal=false
Type=Application
Categories=Development;Security;ReverseEngineering;
StartupNotify=true
EOF
```

*(Optional)* To place a clickable shortcut directly on your Desktop as well:

```bash
cp /usr/share/applications/ghidra.desktop ~/Desktop/ && chmod +x ~/Desktop/ghidra.desktop
```

### 2. Refresh the Desktop Database
Update Kali's application menu cache:

```bash
sudo update-desktop-database /usr/share/applications/
```

![Ghidra in Kali Applications Menu](screenshots/05-kali-application-menu.png)
<!-- Replace with your screenshot showing the Ghidra icon inside Kali's Reverse Engineering menu -->

---

## Part 4: Installing Ghidra Extensions

Ghidra supports community and built-in extensions (such as **Ghidrathon** for Python 3 scripting, **BinExport** for binary diffing, or **ret-sync** for debugger synchronization).

### Method 1: Install via the Ghidra GUI (Recommended)
1. Launch `ghidra` and open the **Project Manager** window (do not open a binary in CodeBrowser yet).
2. In the top menu bar, go to **File → Install Extensions...**.
3. Check the boxes next to any bundled extensions you want to enable, or click the **`+` (Add Extension)** icon in the top-right corner to select a downloaded extension `.zip` archive.
4. Click **OK** and restart Ghidra when prompted to activate the extension.

### Method 2: Install via Command Line
Because Ghidra is installed in `/opt` (owned by `root`), GUI extension installs may occasionally hit permission errors unless extracted directly into the Extensions directory:

```bash
sudo unzip <EXTENSION_NAME>.zip -d /opt/ghidra_12.2_PUBLIC/Ghidra/Extensions/
```

Restart Ghidra, then enable the extension under **File → Install Extensions...**.

> [!IMPORTANT]
> Extension builds are tied to specific Ghidra versions. Always ensure the extension `.zip` matches your exact Ghidra version (`12.2`).

---

## Part 5: Updating or Uninstalling Ghidra

### Updating to a Newer Release
Ghidra stores user preferences and project files separately from `/opt`, so upgrading the application directory will not affect your saved projects.

1. **Extract the new release into `/opt`:**
   ```bash
   sudo unzip ghidra_<NEW_VERSION>_PUBLIC_<DATE>.zip -d /opt/
   ```

2. **Remove the previous Ghidra directory:**
   ```bash
   sudo rm -rf /opt/ghidra_12.2_PUBLIC
   ```

3. **Update the terminal symbolic link (`-sf` overwrites the existing link):**
   ```bash
   sudo ln -sf /opt/ghidra_<NEW_VERSION>_PUBLIC/ghidraRun /usr/local/bin/ghidra
   ```

4. **Update the `.desktop` menu entry:**
   ```bash
   sudo sed -i 's/ghidra_12.2_PUBLIC/ghidra_<NEW_VERSION>_PUBLIC/g' /usr/share/applications/ghidra.desktop
   sudo update-desktop-database /usr/share/applications/
   ```

---

### Uninstalling Ghidra Cleanly

1. **Remove the application directory, terminal symlink, and desktop entry:**
   ```bash
   sudo rm -rf /opt/ghidra_*
   sudo rm -f /usr/local/bin/ghidra
   sudo rm -f /usr/share/applications/ghidra.desktop
   sudo update-desktop-database /usr/share/applications/
   ```

2. **Remove user configuration and saved JDK paths *(Optional)*:**
   ```bash
   rm -rf ~/.config/ghidra ~/.ghidra
   ```
   > [!WARNING]
   > Keep your separate project folders intact if you still need your `.gpr` / `.rep` reverse engineering projects.

3. **Remove OpenJDK 25 *(Optional — only if no other tools require it)*:**
   ```bash
   sudo update-alternatives --remove java /opt/java/<JDK_FOLDER>/bin/java
   sudo update-alternatives --remove javac /opt/java/<JDK_FOLDER>/bin/javac
   sudo rm -rf /opt/java/<JDK_FOLDER>
   ```
   *(Remember to also remove the `JAVA_HOME` and `PATH` exports from `~/.zshrc` and run `source ~/.zshrc`.)*

---

## Part 6: Performance Tuning & Troubleshooting

### 1. Increase Ghidra's Maximum Memory (`MAXMEM`)
By default, Ghidra caps its Java heap memory at 2 GB (`2G`), which can cause slowdowns or `OutOfMemoryError` crashes when analyzing large binaries. To increase it (e.g., to 8 GB):

1. Open `/opt/ghidra_12.2_PUBLIC/support/launch.properties`:
   ```bash
   sudo nano /opt/ghidra_12.2_PUBLIC/support/launch.properties
   ```
2. Find the `MAXMEM` line and update it:
   ```properties
   MAXMEM=8G
   ```
3. Save (`Ctrl+O`, `Enter`) and exit (`Ctrl+X`), then restart Ghidra.

### 2. Fix Tiny UI Scaling on HiDPI / 4K Displays
If Ghidra's interface appears too small on high-resolution screens:

1. Open `/opt/ghidra_12.2_PUBLIC/support/launch.properties`:
   ```bash
   sudo nano /opt/ghidra_12.2_PUBLIC/support/launch.properties
   ```
2. Add or uncomment the `Dsun.java2d.uiScale` JVM argument (adjust `2.0` to `1.5` or `2.5` as needed):
   ```properties
   VMARGS=-Dsun.java2d.uiScale=2.0
   ```

### 3. Blank or Flickering Window on Wayland
If you run Kali on a Wayland session and experience rendering glitches or blank Swing windows, force XWayland before launching Ghidra:

```bash
GDK_BACKEND=x11 ghidra
```

To make this permanent for your desktop shortcut, update the `Exec=` line in `/usr/share/applications/ghidra.desktop`:

```ini
Exec=env GDK_BACKEND=x11 /opt/ghidra_12.2_PUBLIC/ghidraRun
```

### 4. Common Auto Analysis Warnings (`MinGW Relocations` / `PDB Universal`)
When analyzing Windows PE executables, Ghidra may display informational popups such as:
- **`MinGW Relocations: MinGW pseudo-relocation list not found`** — Occurs when the binary was compiled with MSVC rather than MinGW.
- **`PDB Universal > Warning: Could not find an appropriate PDB file`** — Occurs when debugging symbols (`.pdb`) are stripped or unavailable.

These warnings are normal and do not affect disassembly or decompilation. You can click **OK** to dismiss them, or uncheck **MinGW Relocations** in the **Analysis Options** dialog prior to running Auto Analysis.

### 5. Resetting a Saved JDK Path
If Ghidra fails to start after you move or update OpenJDK, delete the cached JDK path file so Ghidra prompts you again on next launch:

```bash
rm -f ~/.config/ghidra/ghidra_12.2_PUBLIC/java_home.save
```

---

## Disclaimers

- **Authorized & Educational Use Only:** Ghidra is a powerful software reverse engineering framework intended for legitimate security research, malware analysis, vulnerability discovery, interoperability testing, and educational purposes. Only analyze software and binaries that you own or have explicit legal authorization to examine.
- **System Modifications:** Several commands in this guide require elevated (`sudo`) privileges and modify system-wide directories (`/opt`, `/usr/local/bin`, `/usr/share/applications`) as well as Java alternatives (`update-alternatives`). Always verify archive checksums (`SHA-256`) before extracting third-party binaries and back up critical configurations before making system changes.
- **No Warranty:** This documentation is provided "as is" without warranty of any kind. The author assumes no responsibility for system misconfigurations, data loss, or misuse of the tools described herein.
- **Trademarks:** Ghidra is developed and maintained by the National Security Agency (NSA) Research Directorate and licensed under the Apache License 2.0. Java and OpenJDK are trademarks of Oracle and/or its affiliates. Kali Linux is a trademark of OffSec.

---

## References

- **Ghidra Official Website & Documentation:** [https://ghidra-sre.org/](https://ghidra-sre.org/)
- **Ghidra Official GitHub Repository & Releases:** [https://github.com/NationalSecurityAgency/ghidra](https://github.com/NationalSecurityAgency/ghidra)
- **Ghidra Installation Guide (Official Docs):** [https://ghidra-sre.org/InstallationGuide.html](https://ghidra-sre.org/InstallationGuide.html)
- **Eclipse Adoptium (Temurin OpenJDK Releases):** [https://adoptium.net/](https://adoptium.net/)
- **OpenJDK Official Project:** [https://openjdk.org/](https://openjdk.org/)
- **Kali Linux Official Documentation:** [https://www.kali.org/docs/](https://www.kali.org/docs/)
- **Freedesktop.org Desktop Entry Specification:** [https://specifications.freedesktop.org/desktop-entry-spec/latest/](https://specifications.freedesktop.org/desktop-entry-spec/latest/)
