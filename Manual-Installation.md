# 🧰 Chrootux

**Chrootux** is a lightweight chroot environment launcher and manager written in C++. This project allows you to easily mount, start, and clean up minimal Linux environments from Termux or standard Linux systems.

---

## 📦 Requirements

- Linux-based OS with `chroot` support (Termux or standard Linux)
- CMake ≥ 3.10
- C++17 compatible compiler (e.g., `g++`)
- Internet connection (for installing dependencies)

---

## 🔧 Dependencies

### Debian / Ubuntu

```bash
sudo apt update
sudo apt install -y   build-essential   cmake   libarchive-dev   libncurses-dev   libcurl4-openssl-dev
```

### Arch Linux / Manjaro

```bash
sudo pacman -Syu
sudo pacman -S   base-devel   cmake   libarchive   ncurses   curl
```

### Fedora / RHEL / CentOS

```bash
sudo dnf install -y   cmake   gcc-c++   libarchive-devel   ncurses-devel   libcurl-devel
```

### Termux (Android)

```bash
pkg update
pkg install -y   clang   cmake   libarchive   ncurses   curl   git
```

---

## 📁 Project Structure

```
Chrootux/
├── CMakeLists.txt
├── include/
│   └── *.h
├── lib/
│   └── *.c
├── src/
│   └── *.cpp
```

---

## 🛠️ Building Chrootux

1. Clone the repository:

```bash
git clone https://github.com/rompelhd/Chrootux/
cd Chrootux
```

2. Create a build directory and compile:

```bash
mkdir build && cd build
cmake ..
make
```

3. The `Chrootux` binary will be created inside the `build/` directory.

---

## 🧠 CMakeLists.txt

Here’s the CMake configuration used to build Chrootux:

```cmake
cmake_minimum_required(VERSION 3.10)
project(Chrootux)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_C_FLAGS "-g -Iinclude")
set(CMAKE_CXX_FLAGS "-g -Iinclude")

file(GLOB_RECURSE CPP_FILES src/*.cpp)
file(GLOB_RECURSE C_FILES lib/*.c)

foreach(C_FILE ${C_FILES})
    get_filename_component(C_FILE_NAME ${C_FILE} NAME_WE)
    add_library(${C_FILE_NAME} SHARED ${C_FILE})
    target_include_directories(${C_FILE_NAME} PRIVATE include)
endforeach()

add_executable(${PROJECT_NAME} ${CPP_FILES})

target_link_libraries(${PROJECT_NAME} archive ncurses curl)
```

---

## ▶️ Usage

Run Chrootux directly:

```bash
./Chrootux
```

You'll be prompted to select a system if more than one exists in:

```
~/machines/<system-name>/
```

Each system has its own mount points (proc, sys, dev, etc.).

> ⚠️ You may need root privileges depending on the mount configuration.

---

## 🧼 Cleanup Issues

If you get errors like:

```
Error cleaning /.../dev: filesystem error: No such file or directory
```

Make sure you **unmount manually**:

```bash
sudo umount -lf /path/to/dev/pts
sudo umount -lf /path/to/dev
sudo umount -lf /path/to/proc
sudo umount -lf /path/to/sys
```
---

## 📓 Notes

- Designed for use in Termux and Linux environments.
- Systems must be placed in:
  ```
  ~/machines/<SystemName>/
  ```
- Fully supports Alpine, Kali Minimal, Debian, etc.
- Handles `/proc`, `/sys`, `/dev`, `/dev/pts` mounting automatically.

---

## 📬 Contact

For issues, bugs, or feature requests, please open an issue on the [GitHub repository](https://github.com/rompelhd/Chrootux/).

---

Enjoy using **Chrootux** 🐧🚀
