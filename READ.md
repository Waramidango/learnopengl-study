# LearnOpenGL Study

[LearnOpenGL](https://learnopengl.com/) を用いた、OpenGL・リアルタイムレンダリングの学習用リポジトリです（ここでの Study は学術調査ではなく「勉強」を意味します）。

Visual Studio などの IDE に依存せず、**WSL 上で CMake を使って自力でビルド・実行できる環境**と、**各技術要素の役割を理解するための日本語学習ドキュメント**を整備することを目的としています。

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

動作確認済みの環境構成です。WSLg により、WSL 上で実行した GUI アプリケーションのウィンドウを Windows 側へ表示し、Windows 側の GPU を利用します。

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
| `GLAD` | GLAD 2 | OpenGL API の関数ローダー（リポジトリ内 `external/glad/` に同梱） |

> ※ 本リポジトリは **WSL2 (Ubuntu) + WSLg** 環境での動作を前提としています。Windows ネイティブ（PowerShell / MSVC / MinGW 等）や macOS でのビルド手順は対象外です。

---

## Quick Start

### 1. 依存パッケージのインストール（Ubuntu / WSL）

```bash
sudo apt update
sudo apt install build-essential cmake git libglfw3-dev
```

> `libglfw3-dev` を導入すると、GLFW のヘッダーファイル・開発用ファイルに加え、実行時ライブラリも依存関係として導入されます。GLAD 2 はリポジトリ内に配置済みのため、別途インストールは不要です。

### 2. リポジトリのクローン

```bash
git clone <このリポジトリのURL>
cd learnopengl-study
```

### 3. ビルド

```bash
cmake -S . -B build
cmake --build build
```

### 4. 実行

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
├── README.md              # 本ファイル（セットアップ・実行手順）
├── CMakeLists.txt         # CMake ビルド設定
├── docs/
│   └── architecture.md    # ツール・OpenGL・WSLg 構成の日本語解説
├── src/
│   └── main.cpp           # エントリーポイント
├── external/
│   └── glad/              # GLAD 2 ローダー（生成済みファイルを配置）
│       ├── include/
│       │   ├── glad/
│       │   │   └── gl.h
│       │   └── KHR/
│       │       └── khrplatform.h
│       └── src/
│           └── gl.c
├── shaders/               # GLSL シェーダー配置予定（Vertex / Fragment）
└── build/                 # CMake 生成物（Git 管理対象外）
```

---

## Documentation

ビルドツールや OpenGL 周辺ライブラリがそれぞれ何を担当し、どう連携しているかの解説は以下にまとめています。

- [アーキテクチャと各技術の役割解説 (`docs/architecture.md`)](./docs/architecture.md)



## Third-Party Licenses

本リポジトリには、以下のサードパーティ製ファイルが含まれます。各ファイル冒頭の著作権表示・ライセンス表記は元のまま保持しています。

- **GLAD 2.0.8** (`external/glad/include/glad/gl.h`, `external/glad/src/gl.c`)
  - `SPDX-License-Identifier: (WTFPL OR CC0-1.0) AND Apache-2.0`（ローダーテンプレート部分は `CC0-1.0` を選択）
  - OpenGL 仕様由来の部分に関する Apache License 2.0 の全文は [`external/glad/LICENSE-Apache-2.0`](./external/glad/LICENSE-Apache-2.0) を参照してください。
  - 生成条件：`--api='gl:core=4.1' --extensions='' c`
- **Khronos `khrplatform.h`** (`external/glad/include/KHR/khrplatform.h`)
  - Copyright (c) 2008-2018 The Khronos Group Inc.
  - ファイル冒頭記載のパーミッシブライセンス（MIT ライセンス相当）に基づき同梱しています。