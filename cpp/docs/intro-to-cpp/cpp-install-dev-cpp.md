---
layout: page
title: How to Install Embarcadero Dev-C++ on Windows 11
description: Install Embarcadero Dev-C++ on Windows, configure its GCC-based compiler, and build a Hello World program.
keywords: install Dev-C++, Embarcadero Dev-C++, C++ IDE Windows, configure GCC Windows, compile C++ program, beginner C++ setup
---

This guide explains how to install **Embarcadero Dev-C++ on Windows 11**, check its compiler configuration, and build a small C++ program. Installer options and bundled compiler versions can vary by release.

---

## **Step 1: Download Dev C++**

1. Open the [Embarcadero Dev-C++ releases](https://github.com/Embarcadero/Dev-Cpp/releases) page.
2. Choose a Windows installer from a release and download it.

> Use the publisher's release page to check the available version and installer details. Do not assume every package includes the same compiler components.

---

## **Step 2: Install Dev C++**

1. Run the downloaded `.exe` file.
2. Follow the installation wizard:

   * Click **Next** on welcome screen.
   * Choose an installation location.
   * Click **Next** and **Install**.
3. Wait for the installation to complete and click **Finish**.

---

## **Step 3: Launch Dev C++**

1. Open **Dev C++** from Start Menu or desktop shortcut.
2. You should see the main IDE window.

---

## **Step 4: Configure the Compiler (if needed)**

If the IDE does not detect its GCC-based compiler after installation:

1. Go to **Tools → Compiler Options → Compiler Settings → Executables**.
2. Check the **Compiler's installation directory** path:

   * Check the compiler directory selected during installation; its location depends on the release and installer options.
3. Make sure the following executables exist in `bin` folder inside the compiler directory:

   * `gcc.exe`
   * `g++.exe`
   * `gdb.exe` (optional for debugging)
4. If not, you may need to **download MinGW** separately and set the path.

---

## **Step 5: Test the Compiler**

1. Open Dev C++ → **File → New → Source File**.
2. Write a simple program:

```cpp
#include <iostream>
using namespace std;

int main() {
    cout << "Hello, World!" << endl;
    return 0;
}
```

3. Save the file as `hello.cpp`.
4. Click **Execute → Compile & Run** (or press `F11`).
5. You should see a console window displaying:

```
Hello, World!
```

✅ If this works, your Dev C++ installation and compiler are properly configured.

---

## **Optional Step 6: Set Environment Variable (for command-line use)**

If you want to compile programs using Command Prompt:

1. Add the path to the `bin` folder of your MinGW compiler to **Windows PATH**:

   * Right-click **This PC → Properties → Advanced system settings → Environment Variables → Path → Edit → New → Paste path to bin**.
   * Example: `C:\Program Files\Dev-Cpp\MinGW64\bin`
2. Open Command Prompt and type:

   ```
   g++ --version
   ```

   You should see the GCC version.

---

