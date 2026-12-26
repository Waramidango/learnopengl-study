# Architecture & Core Concepts

このドキュメントでは、本リポジトリを構成するビルドツール・グラフィックスライブラリ・WSLg 環境が、それぞれどのような役割を持ち、どのように連携しているかを整理します。

## Learning Policy

単に LearnOpenGL のコードをコピーして動かすのではなく、以下を確認しながら学習します。

- 何をインストールしているのか、外部ライブラリは何のために存在するのか
- コンパイラと CMake がどのようにプログラムをビルドしているのか
- GLFW・GLAD・OpenGL・GLSL の役割の違い
- CPU 側の C++ と GPU 側のシェーダーがどう連携し、GPU 上で何が実行されているのか

特に次の流れを常に意識します。

```text
C++ / CPU
    ↓
OpenGL API
    ↓
OpenGL driver
    ↓
GPU
    ↓
GLSL shader
    ↓
画面
```

---

## 1. Build System（コンパイルと CMake の仕組み）

### build-essential と g++

`build-essential` は Ubuntu で C/C++ 開発を行うための基本パッケージ群です。

```text
build-essential
├── gcc    # C コンパイラ（GLAD の gl.c のコンパイルに使用）
├── g++    # C++ コンパイラ（main.cpp などのコンパイルに使用）
├── make   # ビルド実行ツール
└── その他、C/C++ 開発に必要な基本パッケージ
```

コンパイラはソースコードをコンピュータが実行できる形式へ変換します。

```text
main.cpp  ──▶  g++  ──▶  実行可能ファイル
```

### CMake の役割

CMake 自体はコンパイラではなく、**「どのソースコードを、どのライブラリと組み合わせ、どのようにビルドするか」を設定・生成するツール**です。

```text
CMakeLists.txt
      ↓
    CMake
      ↓
 ビルドシステム（Makefile 等）
      ↓
  g++ / gcc
      ↓
 実行可能ファイル
```

### `CMakeLists.txt` の構成と GLAD の扱い

現在の `CMakeLists.txt` は以下の通りです。

```cmake
cmake_minimum_required(VERSION 3.20)

project(learnopengl-study LANGUAGES C CXX)

set(CMAKE_CXX_STANDARD 17)
set(CMAKE_CXX_STANDARD_REQUIRED ON)

find_package(glfw3 REQUIRED)

add_executable(learnopengl-study
    src/main.cpp
    external/glad/src/gl.c
)

target_include_directories(learnopengl-study
    PRIVATE
    external/glad/include
)

target_link_libraries(learnopengl-study
    PRIVATE
    glfw
)
```

ポイントは以下の 3 点です。

1. **C 言語の有効化 (`LANGUAGES C CXX`)**
   GLAD の実装ファイル `external/glad/src/gl.c` は C 言語で書かれているため、C++ (`CXX`) に加えて C (`C`) も有効にしています。

   ```text
   CMake
    ├── src/main.cpp          ──▶ C++ (g++)
    └── external/glad/src/gl.c ──▶ C   (gcc)
   ```

2. **ヘッダー探索パスの指定 (`target_include_directories`)**
   `external/glad/include` を追加することで、ソースコード内から `#include <glad/gl.h>` で GLAD のヘッダーを参照できます。

3. **外部ライブラリのリンク (`find_package` / `target_link_libraries`)**
   `apt` で導入した GLFW を `find_package(glfw3 REQUIRED)` で検出し、実行ファイルへリンクしています。

---

## 2. OpenGL Ecosystem（各ライブラリの役割分担）

本プロジェクトでは、複数のライブラリと API が異なる層を担当しています。

```text
              ┌──────────────┐
              │   C++ code   │
              │   main.cpp   │
              └──────┬───────┘
                     │
                     ↓
              ┌──────────────┐
              │    GLFW      │
              │ Window/Input │
              │   Context    │
              └──────┬───────┘
                     │
                     ↓
              ┌──────────────┐
              │   OpenGL     │
              │ Graphics API │
              └──────┬───────┘
                     │
             ┌───────┴────────┐
             ↓                ↓
      ┌─────────────┐  ┌─────────────┐
      │    GLAD     │  │    GLSL     │
      │ OpenGL      │  │   Shader    │
      │ function    │  │   program   │
      │ loader      │  │             │
      └─────────────┘  └─────────────┘
```

### GLFW（ウィンドウ・入力・コンテキスト管理）

**GLFW 自体はグラフィックスを描画するライブラリではありません。**
OpenGL を使って描画するための「ウィンドウと実行環境（コンテキスト）」を用意します。

主な役割：
- ウィンドウの作成（例：`glfwCreateWindow(800, 600, "LearnOpenGL Study", nullptr, nullptr)`）
- キーボード・マウス入力の処理
- OpenGL コンテキストの作成
- ウィンドウイベントの処理・バッファの交換

### OpenGL（グラフィックス API）

GPU を利用して 2D・3D グラフィックスを描画するための API です。GLFW が用意した環境の上で、実際のグラフィックス処理を行います。

主な処理：
- 頂点データを GPU へ送る
- バッファの作成
- シェーダーの利用
- テクスチャの扱い
- 描画命令の発行

### GLAD（OpenGL 関数ローダー）

OpenGL では、実行時に GPU ドライバから各 OpenGL 関数のアドレスを取得して利用する必要があります。GLAD はそのロード処理を担当します。

```text
C++ program ──▶ GLAD ──▶ OpenGL functions ──▶ GPU driver ──▶ GPU
```

本プロジェクトでは GLAD 2 を使用し、GLFW で OpenGL コンテキストを作成した後に以下のように関数をロードします。

```cpp
#include <glad/gl.h>

// コンテキスト作成後に実行
gladLoadGL((GLADloadfunc)glfwGetProcAddress);
```

ロードが完了すると、`glGetString(GL_VERSION)` などの OpenGL 関数を C++ から呼び出せるようになります。

### GLSL（シェーダー言語）

GLSL（OpenGL Shading Language）は、C++ とは別に **GPU 上で実行される処理**を記述するための言語です。

```text
C++ program ──▶ OpenGL API ──▶ GPU ──▶ GLSL shader ──▶ 画面上のピクセル
```

今後の学習対象：Vertex Shader / Fragment Shader / 座標変換 / ライティング / テクスチャ / ポストプロセス

---

## 3. WSLg / GPU 描画フロー（Current Status）

WSLg を利用することで、WSL 内の Linux アプリケーションから Windows 側の GPU とウィンドウシステムへ橋渡ししています。

```text
Windows
   ├── GPU (Intel Iris Xe Graphics)
   └── WSLg
        ↓
       WSL (Ubuntu)
        ├── C++ program
        ├── GLFW
        └── OpenGL (Mesa)
```

現在の実装では、プログラム実行から画面表示まで以下の経路で動作することを確認済みです。

```text
main.cpp
  ↓
GLFW
  ├─ ウィンドウ作成
  ├─ OpenGL コンテキスト作成
  └─ glfwGetProcAddress
        ↓
GLAD
  └─ OpenGL 関数を読み込む
        ↓
OpenGL API
  ├─ glClearColor
  ├─ glClear
  └─ glViewport
        ↓
Mesa (26.0.8)
        ↓
D3D12 (GALLIUM_DRIVER=d3d12)
        ↓
Intel Iris Xe Graphics
        ↓
WSLg
        ↓
Windows 側にウィンドウを表示
```