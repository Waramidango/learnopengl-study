# LearnOpenGL Study

[LearnOpenGL](https://learnopengl.com/) を用いた、OpenGL・リアルタイムレンダリングの学習用リポジトリです。

ここでの「Study」は学術調査ではなく、「勉強」を意味します。

Visual Studio などの IDE に依存せず、**WSL 上で CMake を使って自力でビルド・実行できる環境**と、**各技術要素の役割を理解するための日本語学習ドキュメント**を整備することを目的としています。

本リポジトリは LearnOpenGL の公式リポジトリではなく、個人による学習プロジェクトです。

---

## Goals

- OpenGL の基本的な描画パイプラインを理解する
- C++ から OpenGL を利用する方法を理解する
- シェーダー（GLSL）の仕組みを理解する
- CMake による C++ プロジェクトのビルド方法を理解する
- 外部ライブラリの依存関係を把握し、自分で管理できるようにする
- CPU 側の C++ と GPU 側の GLSL の連携を理解する
- 最終的に、リアルタイムレンダリングの仕組みを自分で実装・改造できるようにする

---

## Verified Environment

動作確認済みの環境構成です。

WSLg により、WSL 上で実行した GUI アプリケーションのウィンドウを Windows 側へ表示し、Windows 側の GPU を利用します。

- **OS:** Windows 11 / WSL2 (Ubuntu) / WSLg
- **OpenGL Runtime:** OpenGL 4.1 (Compatibility Profile) / Mesa 26.0.8-1ubuntu0.3
- **GPU Backend:** Mesa D3D12 (Intel Iris Xe Graphics)

| Tool / Library | Version | Purpose |
| --- | --- | --- |
| `build-essential` | Ubuntu package | C/C++ ビルドに必要な基本パッケージ群（gcc, g++, make 等） |
| `g++` | 15.2.0 | C++ コンパイラ |
| `CMake` | 4.2.3 | ビルド設定管理 |
| `Git` | 2.53.0 | バージョン管理 |
| `GLFW` | 3.4 | ウィンドウ作成・入力処理・OpenGL コンテキスト管理 |
| `GLAD` | GLAD 2.0.8 | OpenGL API の関数ローダー（`external/glad/` に同梱） |

> **Note**
>
> 本リポジトリは **WSL2 (Ubuntu) + WSLg** 環境での動作を前提としています。
>
> Windows ネイティブ（PowerShell / MSVC / MinGW 等）や macOS でのビルド手順は対象外です。

---

## Quick Start

### 1. 依存パッケージのインストール（Ubuntu / WSL）

```bash
sudo apt update
sudo apt install build-essential cmake git libglfw3-dev
```

`libglfw3-dev` を導入すると、GLFW のヘッダーファイル・開発用ファイルに加え、実行時ライブラリも依存関係として導入されます。

GLAD 2 はリポジトリ内に配置済みのため、別途インストールする必要はありません。

### 2. リポジトリのクローン

```bash
git clone https://github.com/Waramidango/learnopengl-study.git
cd learnopengl-study
```

### 3. コード作成
```bssh
learnopengl-study/
├── text/
    └── 01_Hello_Window.md
```
textディレクトリ内の日本語学習ドキュメントを参照しながらsrc内にコードを作成して学習を進めてください。

### 4. ビルド

CMake を使用してビルドします。

```bash
cmake -S . -B build
cmake --build build
```

### 5. 実行

```bash
./build/learnopengl-study
```

WSL 上で D3D12 バックエンド（Windows 側 GPU）を明示して実行する場合：

```bash
GALLIUM_DRIVER=d3d12 ./build/learnopengl-study
```

---

## Project Structure


```text
learnopengl-study/
├── .gitignore
├── README.md                   # 本ファイル
├── CMakeLists.txt              # CMake ビルド設定
├── docs/
│   └── architecture.md         # ツール・OpenGL・WSLg 構成の日本語解説
├── text/                       # 各章の日本語学習ドキュメント（Markdown）
│   ├── 01_Hello_Window.md
│   └── ...                     
├── src/
│   └── main.cpp                # エントリーポイント
├── external/
│   └── glad/                   # GLAD 2 ローダー
│       ├── LICENSE-Apache-2.0
│       ├── include/
│       │   ├── glad/
│       │   │   └── gl.h
│       │   └── KHR/
│       │       └── khrplatform.h
│       └── src/
│           └── gl.c
├── shaders/                    # GLSL シェーダー配置予定
└── build/                      # CMake 生成物（Git 管理対象外）
```

`text/` には、LearnOpenGL の各章に対応する日本語学習ドキュメントを Markdown 形式で配置します。

`docs/` は開発環境やツール構成の解説、

`build/` は CMake によって生成されるディレクトリです。

ビルド成果物は Git の管理対象から除外し、ソースコードとビルド生成物を分離しています。

---

## Documentation

ビルドツールや OpenGL 周辺ライブラリがそれぞれ何を担当し、どのように連携しているかを日本語で解説しています。

- [アーキテクチャと各技術の役割解説](docs/architecture.md)

単にコードを動作させるだけでなく、各技術の役割や処理の流れを理解することを重視しています。

---

## Learning Policy

本リポジトリでは、LearnOpenGL のコードを単にコピーして実行するのではなく、以下の内容を確認しながら学習を進めます。

- 何をインストールしているのか
- それぞれのライブラリが何を担当しているのか
- CMake が何をしているのか
- コンパイラがどのようにプログラムをビルドしているのか
- OpenGL の関数がどのように読み込まれるのか
- CPU 側の C++ と GPU 側の GLSL がどのように連携するのか
- 描画処理がどのような順序で実行されるのか

また、外部ライブラリやビルド環境についても、可能な限り依存関係を明示して管理します。

---

## Third-Party Licenses

本リポジトリには、サードパーティ製のソースコードおよびヘッダーファイルが含まれます。

これらのファイルには、それぞれの著作権者が定めたライセンスが適用されます。

### GLAD 2

- **Version:** GLAD 2.0.8
- **Project:** [Dav1dde/glad](https://github.com/Dav1dde/glad)
- **Files:**
  - `external/glad/include/glad/gl.h`
  - `external/glad/src/gl.c`

生成された GLAD 2 のファイルには、以下の SPDX ライセンス識別子が記載されています。

```text
SPDX-License-Identifier: (WTFPL OR CC0-1.0) AND Apache-2.0
```

本リポジトリでは、ローダーテンプレート部分について `CC0-1.0` を選択しています。

OpenGL 仕様由来の部分には Apache License 2.0 が適用されます。

Apache License 2.0 の全文は、以下のファイルに収録しています。

```text
external/glad/LICENSE-Apache-2.0
```

GLAD 2 の生成条件：

```bash
--api='gl:core=4.1' --extensions='' c
```

生成されたファイルの著作権表示およびライセンス表記は保持しています。

### Khronos khrplatform.h

- **File:** `external/glad/include/KHR/khrplatform.h`
- **Copyright:** Copyright (c) 2008-2018 The Khronos Group Inc.
- **Source:** [Khronos EGL Registry](https://registry.khronos.org/EGL/api/KHR/khrplatform.h)

このファイルは、ファイル冒頭に記載されたパーミッシブライセンス（MIT ライセンス相当）に基づいて同梱しています。

元の著作権表示およびライセンス文は保持しています。

### GLFW

- **Version:** 3.4
- **Project:** [GLFW](https://www.glfw.org/)

GLFW は Ubuntu の `libglfw3-dev` パッケージを通じて導入します。

本リポジトリには GLFW のソースコードやバイナリを直接同梱していません。

---

## Attribution and License

### LearnOpenGL

This repository is an independent educational project based on
[LearnOpenGL](https://learnopengl.com/) by Joey de Vries.

The original LearnOpenGL code samples are licensed under the
[Creative Commons Attribution-NonCommercial 4.0 International
(CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/).

**Original author:** Joey de Vries

- Website: https://learnopengl.com/
- Original code repository: https://github.com/JoeyDeVries/LearnOpenGL
- X: https://twitter.com/JoeyDeVriez

Copyright © Joey de Vries.

### Modifications

Some example implementations are adapted from LearnOpenGL for educational purposes.

The modifications include:

- Updating OpenGL function loading to support GLAD 2 instead of the GLAD version used in the original tutorials.
- Adapting the build system to CMake.
- Configuring the development environment for WSL2 and WSLg.
- Adding original Japanese documentation explaining the development environment and related technologies.

The original LearnOpenGL code and its adaptations remain subject to the applicable CC BY-NC 4.0 license conditions.

### Original Content

The Japanese documentation and independently written code in this repository are separate from the original LearnOpenGL materials.

Their inclusion in this repository does not imply that Joey de Vries is the author of those original contributions.

Any portions derived from LearnOpenGL remain subject to the original license conditions.

### Third-Party Components

Third-party components, including GLAD 2 and Khronos headers, are distributed under their respective licenses.

The CC BY-NC 4.0 license applicable to LearnOpenGL materials does not replace the licenses of these third-party components.

---

## Disclaimer

This repository is an independent personal educational project.

It is not officially affiliated with, maintained by, or endorsed by LearnOpenGL or Joey de Vries.

For the original tutorials and the latest information, please refer to the official website:

https://learnopengl.com/