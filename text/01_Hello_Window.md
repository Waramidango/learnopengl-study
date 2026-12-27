# 01 Hello Window

**対応するLearnOpenGLの章：**
[LearnOpenGL - Hello Window](https://learnopengl.com/Getting-started/Hello-Window)

---

## はじめに

この章では、OpenGLを利用するためのウィンドウを作成します。

GLFWによるウィンドウの作成、GLADによるOpenGL関数の読み込み、レンダーループの作成、キーボード入力の処理などを学びます。

### GLADのバージョンについて

LearnOpenGLの原文では、GLAD 1を使用した以下のコードが登場します。

```cpp
#include <glad/glad.h>
```

```cpp
gladLoadGLLoader(
    reinterpret_cast<GLADloadproc>(glfwGetProcAddress)
);
```

しかし、本リポジトリでは **GLAD 2** を使用しているため、以下のように変更します。

```cpp
#include <glad/gl.h>
```

```cpp
gladLoadGL(
    reinterpret_cast<GLADloadfunc>(glfwGetProcAddress)
);
```

GLADのバージョンによって関数名や型名が異なるため、注意してください。

---

# 1. GLFW

## 1.1 初期設定

まず、`main.cpp` ファイルを作成します。

GLFWを使用してウィンドウを作成する準備を進めましょう。

最初に必要なヘッダーファイルをインクルードします。

**main.cpp**

```cpp
#include <iostream>

#include <glad/gl.h>
#include <GLFW/glfw3.h>
```

`iostream` は、エラーメッセージなどをコンソールに表示するために使用します。

`glad/gl.h` はGLAD 2のヘッダーファイルです。

`GLFW/glfw3.h` はGLFWのヘッダーファイルです。

GLADのヘッダーファイルは、GLFWよりも先にインクルードしてください。

次に、メイン関数を作成します。

**main.cpp**

```cpp
int main()
{
    glfwInit();

    glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
    glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
    glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);

    // glfwWindowHint(GLFW_OPENGL_FORWARD_COMPAT, GL_TRUE);

    return 0;
}
```

それぞれの処理を確認していきます。

### glfwInit()

```cpp
glfwInit();
```

GLFWライブラリを初期化する関数です。

GLFWを使用するための準備を行います。

実際のアプリケーションでは、初期化に失敗した場合のエラー処理も追加することが望ましいです。

### glfwWindowHint()

```cpp
glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
```

`glfwWindowHint()` は、これから作成するウィンドウやOpenGLコンテキストに関する設定を指定する関数です。

基本的には以下の形式で使用します。

```cpp
glfwWindowHint(設定項目, 設定値);
```

今回の2行では、OpenGLのバージョンとして3.3を要求しています。

- `GLFW_CONTEXT_VERSION_MAJOR`：メジャーバージョン
- `GLFW_CONTEXT_VERSION_MINOR`：マイナーバージョン

つまり、OpenGL 3.3のコンテキストを要求しています。

環境によっては、要求したバージョンより新しいOpenGLコンテキストが作成されることもあります。

### GLFW_OPENGL_PROFILE

```cpp
glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);
```

OpenGLのプロファイルを指定しています。

今回は `GLFW_OPENGL_CORE_PROFILE` を指定しています。

Core Profileは、古い非推奨の機能を除外したOpenGLの機能セットです。

古いOpenGLの機能に依存せず、現代的なOpenGLの使い方を学習するために指定しています。

なお、Core Profileを指定すること自体が、描画処理の高速化を保証するわけではありません。

### GLFW_OPENGL_FORWARD_COMPAT

```cpp
// glfwWindowHint(GLFW_OPENGL_FORWARD_COMPAT, GL_TRUE);
```

これは、前方互換性を持つOpenGLコンテキストを要求する設定です。

macOSでOpenGL 3.3以降のCore Profileを使用する場合などに必要になります。

本リポジトリはWSL2環境を対象としているため、通常はコメントアウトしたままで構いません。

### 動作確認

この段階で一度コンパイルしてみましょう。

コンパイルやリンクに失敗する場合は、GLFWやGLADのヘッダーファイル、ライブラリ、CMakeの設定などを確認してください。

---

## 1.2 ウィンドウの作成

次に、ウィンドウを作成します。

`main()` 内の `return 0;` より前に、以下のコードを追加してください。

**main.cpp**

```cpp
GLFWwindow* window = glfwCreateWindow(
    800, 600, "LearnOpenGL", NULL, NULL
);

if (window == NULL)
{
    std::cout << "Failed to create GLFW window" << std::endl;
    glfwTerminate();
    return -1;
}

glfwMakeContextCurrent(window);
```

### glfwCreateWindow()

```cpp
GLFWwindow* window = glfwCreateWindow(
    800, 600, "LearnOpenGL", NULL, NULL
);
```

`glfwCreateWindow()` は、新しいウィンドウを作成する関数です。

基本的には以下の形式で使用します。

```cpp
glfwCreateWindow(
    横幅,
    高さ,
    ウィンドウタイトル,
    モニター,
    リソース共有先
);
```

今回の設定は以下のとおりです。

| 引数 | 値 | 意味 |
|---|---|---|
| 第1引数 | 800 | ウィンドウの横幅 |
| 第2引数 | 600 | ウィンドウの高さ |
| 第3引数 | "LearnOpenGL" | ウィンドウタイトル |
| 第4引数 | NULL | ウィンドウモードで作成 |
| 第5引数 | NULL | 他のコンテキストとリソースを共有しない |

`glfwCreateWindow()` は、作成したウィンドウを操作するためのポインタを返します。

そのポインタを `window` という変数に格納しています。

```cpp
GLFWwindow* window
```

`GLFWwindow` は、GLFWが定義しているウィンドウを表す型です。

`*` はポインタを表しています。

つまり、`window` には作成されたウィンドウを参照するための情報が格納されます。

### ウィンドウ作成のエラー処理

```cpp
if (window == NULL)
{
    std::cout << "Failed to create GLFW window" << std::endl;
    glfwTerminate();
    return -1;
}
```

ウィンドウの作成に失敗した場合、`glfwCreateWindow()` は `NULL` を返します。

そのため、`window == NULL` で作成に失敗したかどうかを確認しています。

失敗した場合は、エラーメッセージを表示してGLFWを終了します。

### glfwMakeContextCurrent()

```cpp
glfwMakeContextCurrent(window);
```

作成したウィンドウのOpenGLコンテキストを、現在のスレッドで使用するコンテキストとして設定します。

OpenGLコンテキストとは、OpenGLの描画処理に必要な状態やリソースを管理する仕組みです。

OpenGLの関数を使用する前に、適切なコンテキストを現在のスレッドに設定する必要があります。

今回の場合は、先ほど作成した `window` のOpenGLコンテキストを使用するように指定しています。

---

# 2. GLAD

ウィンドウとOpenGLコンテキストを作成できたので、次にGLADを初期化します。

GLADは、OpenGLの関数を使用するために必要な関数ポインタを読み込むライブラリです。

`glfwMakeContextCurrent(window);` の後に、以下のコードを追加してください。

**main.cpp**

```cpp
if (!gladLoadGL(
    reinterpret_cast<GLADloadfunc>(glfwGetProcAddress)
))
{
    std::cout << "Failed to initialize GLAD" << std::endl;
    glfwTerminate();
    return -1;
}
```

### glfwGetProcAddress

`glfwGetProcAddress()` は、OpenGLの関数のアドレスを取得するための関数です。

OpenGLの関数がメモリ上のどこに配置されているかは、OSやドライバなどの環境によって異なります。

そのため、実行環境に応じて関数のアドレスを取得する必要があります。

### GLADloadfunc

```cpp
reinterpret_cast<GLADloadfunc>(glfwGetProcAddress)
```

`GLADloadfunc` は、GLAD 2が関数アドレスの取得処理を受け取るための関数ポインタ型です。

`reinterpret_cast` は、C++の型キャストの一種です。

ここでは、`glfwGetProcAddress` をGLAD 2が受け取る関数ポインタ型に変換しています。

### gladLoadGL()

```cpp
gladLoadGL(
    reinterpret_cast<GLADloadfunc>(glfwGetProcAddress)
);
```

`gladLoadGL()` は、OpenGLの関数を読み込むためのGLAD 2の関数です。

読み込みに成功すると、読み込まれたOpenGLのバージョンを表す値を返します。

失敗した場合は `0` を返します。

そのため、以下のように記述することで、初期化に失敗した場合のエラー処理を行えます。

```cpp
if (!gladLoadGL(...))
{
    // エラー処理
}
```

---

# 3. ビューポート

ウィンドウを作成しただけでは、OpenGLの描画領域を適切に管理できるとは限りません。

OpenGLが描画する領域を設定するために、ビューポートを使用します。

また、ユーザーがウィンドウのサイズを変更した場合にも、描画領域を更新できるようにします。

## 3.1 コールバック関数の定義

まず、`main()` より前に以下の関数を定義してください。

**main.cpp**

```cpp
void framebuffer_size_callback(
    GLFWwindow* window,
    int width,
    int height
)
{
    glViewport(0, 0, width, height);
}
```

この関数は、フレームバッファのサイズが変更された際に呼び出されるコールバック関数です。

コールバック関数とは、特定のイベントが発生したときに呼び出される関数のことです。

今回は、フレームバッファのサイズ変更というイベントに対応しています。

なお、関数を `main()` より後に定義する場合は、事前にプロトタイプ宣言が必要です。

## 3.2 glViewport()

```cpp
glViewport(0, 0, width, height);
```

`glViewport()` は、OpenGLのビューポートを設定する関数です。

基本的には以下の形式で使用します。

```cpp
glViewport(x, y, width, height);
```

| 引数 | 意味 |
|---|---|
| x | ビューポートの左下隅のX座標 |
| y | ビューポートの左下隅のY座標 |
| width | ビューポートの幅 |
| height | ビューポートの高さ |

ビューポートの位置は、OpenGLのウィンドウ座標系で指定します。

通常、左下が原点となります。

今回の場合は、ビューポートの左下隅を `(0, 0)` に設定し、フレームバッファの幅と高さに合わせています。

ここで指定する幅と高さは、ウィンドウの論理的なサイズではなく、フレームバッファのピクセル単位のサイズです。

高DPI環境では、ウィンドウサイズとフレームバッファサイズが異なることがあります。

## 3.3 コールバック関数の登録

関数を定義しただけでは、サイズ変更時に自動で実行されません。

そこで、GLFWにコールバック関数を登録します。

`main()` 内で、ウィンドウを作成した後に以下のコードを追加してください。

**main.cpp**

```cpp
glfwSetFramebufferSizeCallback(
    window,
    framebuffer_size_callback
);
```

### glfwSetFramebufferSizeCallback()

```cpp
glfwSetFramebufferSizeCallback(
    window,
    framebuffer_size_callback
);
```

この関数は、フレームバッファのサイズ変更時に実行する関数をGLFWに登録します。

- 第1引数：対象となるウィンドウ
- 第2引数：実行するコールバック関数

今回の場合は、`window` のフレームバッファサイズが変更された際に、`framebuffer_size_callback()` が呼び出されるように設定しています。

なお、初期状態のビューポートサイズを明示的に設定したい場合は、`glfwGetFramebufferSize()` で実際のフレームバッファサイズを取得してから `glViewport()` を呼び出すこともできます。

---

# 4. レンダーループ

ウィンドウを作成できましたが、このままではプログラムが終了してしまいます。

そこで、ウィンドウを表示し続けるためのレンダーループを作成します。

`main()` 内の `return 0;` より前に、以下のコードを追加してください。

**main.cpp**

```cpp
while (!glfwWindowShouldClose(window))
{
    glfwSwapBuffers(window);
    glfwPollEvents();
}
```

この `while` 文は、ウィンドウを閉じるよう指示されるまで繰り返し実行されます。

## 4.1 glfwWindowShouldClose()

```cpp
glfwWindowShouldClose(window)
```

GLFWが管理している、ウィンドウを閉じるべきかどうかを示すフラグを確認する関数です。

- `false`：ウィンドウを閉じる指示がない
- `true`：ウィンドウを閉じる指示がある

今回の条件式では、先頭に `!` が付いています。

```cpp
while (!glfwWindowShouldClose(window))
```

`!` は論理否定を表す演算子です。

つまり、ウィンドウを閉じる指示がない間はループを続けます。

## 4.2 glfwSwapBuffers()

```cpp
glfwSwapBuffers(window);
```

`glfwSwapBuffers()` は、ウィンドウのフロントバッファとバックバッファを交換する関数です。

OpenGLでは、一般的にダブルバッファリングという仕組みを利用します。

### ダブルバッファリング

ダブルバッファリングでは、主に以下の2つのバッファを使用します。

- **フロントバッファ**：現在表示されている画像
- **バックバッファ**：次に表示する画像を描画するための領域

描画処理はバックバッファに対して行われます。

描画が完了したら、バックバッファとフロントバッファを交換します。

これにより、描画途中の画像が表示されることを防ぎ、画面のちらつきを軽減できます。

## 4.3 glfwPollEvents()

```cpp
glfwPollEvents();
```

`glfwPollEvents()` は、GLFWが受け取ったイベントを処理する関数です。

例えば、以下のようなイベントを扱います。

- キーボード入力
- マウス操作
- ウィンドウサイズの変更
- ウィンドウを閉じる操作

登録されているコールバック関数も、対応するイベントの処理時に呼び出されます。

今回の場合、フレームバッファのサイズが変更されると、登録した `framebuffer_size_callback()` が実行されます。

---

# 5. GLFWの終了処理

レンダーループが終了したら、GLFWが使用していたリソースを解放します。

`while` 文の外側に、以下のコードを追加してください。

**main.cpp**

```cpp
glfwTerminate();
return 0;
```

### glfwTerminate()

```cpp
glfwTerminate();
```

GLFWを終了し、GLFWが管理しているリソースを解放する関数です。

### return 0

```cpp
return 0;
```

`main()` 関数を終了します。

通常、`0` はプログラムが正常終了したことを表します。

### 動作確認

ここまで実装できたら、コンパイルして実行してみましょう。

```bash
cmake -S . -B build
cmake --build build
./build/learnopengl-study
```

黒いウィンドウが表示されれば、基本的なウィンドウ作成は成功です。

まだ何も描画していないため、退屈な画面ですね。

---

# 6. キーボード入力

ウィンドウを表示できたので、次はキーボード入力を処理してみましょう。

今回は、ESCキーを押すとウィンドウを閉じるようにします。

## 6.1 入力処理関数の定義

`framebuffer_size_callback()` と同様に、`main()` より前に以下の関数を定義します。

**main.cpp**

```cpp
void processInput(GLFWwindow* window)
{
    if (glfwGetKey(window, GLFW_KEY_ESCAPE) == GLFW_PRESS)
    {
        glfwSetWindowShouldClose(window, true);
    }
}
```

### glfwGetKey()

```cpp
glfwGetKey(window, GLFW_KEY_ESCAPE)
```

指定したキーの現在の状態を取得する関数です。

基本的には以下の形式で使用します。

```cpp
glfwGetKey(対象ウィンドウ, キー);
```

今回の場合は、`window` に対してESCキーが押されているかを確認しています。

主な戻り値は以下の2つです。

| 戻り値 | 意味 |
|---|---|
| `GLFW_PRESS` | キーが押されている |
| `GLFW_RELEASE` | キーが押されていない |

### glfwSetWindowShouldClose()

```cpp
glfwSetWindowShouldClose(window, true);
```

ウィンドウを閉じるべきかどうかを示すフラグを設定する関数です。

今回の場合は、`window` の終了フラグを `true` に設定しています。

これにより、次に以下の条件式が評価されたとき、条件が偽になります。

```cpp
while (!glfwWindowShouldClose(window))
```

その結果、レンダーループが終了します。

## 6.2 レンダーループへの追加

定義した `processInput()` をレンダーループ内で呼び出します。

**main.cpp**

```cpp
while (!glfwWindowShouldClose(window))
{
    glfwPollEvents();

    processInput(window);

    glfwSwapBuffers(window);
}
```

これにより、各ループでキーボード入力を確認できるようになります。

### 試してみよう

`GLFW_KEY_ESCAPE` を別のキーに変更してみましょう。

例えば、スペースキーに変更する場合は以下のようにします。

```cpp
GLFW_KEY_SPACE
```

任意のキーでウィンドウを終了できることを確認してみてください。

これだけでも、退屈な黒い画面を制御できている感覚が出てきます。

---

# 7. レンダリング

最後に、OpenGLを使用して画面の色を変更してみましょう。

OpenGLでは、一般的に各フレームの描画を開始する前に、必要なバッファをクリアします。

これは、以前の描画内容が意図せず残ることを防ぐためです。

レンダーループ内に、以下のコードを追加してください。

**main.cpp**

```cpp
glClearColor(0.2f, 0.3f, 0.3f, 1.0f);
glClear(GL_COLOR_BUFFER_BIT);
```

## 7.1 glClearColor()

```cpp
glClearColor(0.2f, 0.3f, 0.3f, 1.0f);
```

`glClearColor()` は、カラーバッファをクリアする際に使用する色を設定する関数です。

4つの引数はRGBAを表します。

| 引数 | 意味 | 今回の値 |
|---|---|---|
| 第1引数 | Red（赤） | 0.2 |
| 第2引数 | Green（緑） | 0.3 |
| 第3引数 | Blue（青） | 0.3 |
| 第4引数 | Alpha（アルファ） | 1.0 |

各値は、通常 `0.0` から `1.0` の範囲で指定します。

今回は暗い青緑色を設定しています。

ただし、`glClearColor()` はクリア色を設定するだけで、実際に画面をクリアするわけではありません。

## 7.2 glClear()

```cpp
glClear(GL_COLOR_BUFFER_BIT);
```

`glClear()` は、指定したバッファをクリアする関数です。

`GL_COLOR_BUFFER_BIT` は、カラーバッファをクリアすることを指定する定数です。

カラーバッファは、各ピクセルの色情報を保持する領域です。

今回のダブルバッファ構成では、通常、描画対象となっているバックバッファがクリアされます。

### glClearColor()との違い

この2つの関数は、役割が異なります。

```cpp
glClearColor(0.2f, 0.3f, 0.3f, 1.0f);
```

クリアするときに使用する色を設定します。

```cpp
glClear(GL_COLOR_BUFFER_BIT);
```

設定されている色を使用して、カラーバッファをクリアします。

つまり、`glClearColor()` で色を設定し、`glClear()` で実際にクリアしています。

---

## 7.3 レンダーループの整理

ここまでの内容を踏まえて、レンダーループを整理してみましょう。

**main.cpp**

```cpp
// Render loop
while (!glfwWindowShouldClose(window))
{
    // Event processing
    glfwPollEvents();

    // Input
    processInput(window);

    // Rendering
    glClearColor(0.2f, 0.3f, 0.3f, 1.0f);
    glClear(GL_COLOR_BUFFER_BIT);

    // Swap buffers
    glfwSwapBuffers(window);
}
```

各処理の役割は以下のとおりです。

1. `glfwPollEvents()` でイベントを処理する
2. `processInput()` でキーボード入力を確認する
3. `glClearColor()` でクリア色を設定する
4. `glClear()` でカラーバッファをクリアする
5. `glfwSwapBuffers()` で表示するバッファを交換する

これらの処理を、ウィンドウを閉じるまで繰り返します。

---

# 8. 完成コード

ここまでの内容をまとめた完成コードです。

**main.cpp**

```cpp
#include <iostream>

#include <glad/gl.h>
#include <GLFW/glfw3.h>

// Function declarations
void framebuffer_size_callback(GLFWwindow* window, int width, int height);
void processInput(GLFWwindow* window);

int main()
{
    // Initialize GLFW
    if (!glfwInit())
    {
        std::cout << "Failed to initialize GLFW" << std::endl;
        return -1;
    }

    // Configure OpenGL
    glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
    glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
    glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);

    // glfwWindowHint(GLFW_OPENGL_FORWARD_COMPAT, GL_TRUE);

    // Create window
    GLFWwindow* window = glfwCreateWindow(
        800, 600, "LearnOpenGL", NULL, NULL
    );

    if (window == NULL)
    {
        std::cout << "Failed to create GLFW window" << std::endl;
        glfwTerminate();
        return -1;
    }

    glfwMakeContextCurrent(window);

    // Initialize GLAD 2
    if (!gladLoadGL(
        reinterpret_cast<GLADloadfunc>(glfwGetProcAddress)
    ))
    {
        std::cout << "Failed to initialize GLAD" << std::endl;
        glfwTerminate();
        return -1;
    }

    // Configure viewport
    int framebufferWidth;
    int framebufferHeight;

    glfwGetFramebufferSize(
        window,
        &framebufferWidth,
        &framebufferHeight
    );

    glViewport(0, 0, framebufferWidth, framebufferHeight);

    glfwSetFramebufferSizeCallback(
        window,
        framebuffer_size_callback
    );

    // Render loop
    while (!glfwWindowShouldClose(window))
    {
        // Event processing
        glfwPollEvents();

        // Input
        processInput(window);

        // Rendering
        glClearColor(0.2f, 0.3f, 0.3f, 1.0f);
        glClear(GL_COLOR_BUFFER_BIT);

        // Swap buffers
        glfwSwapBuffers(window);
    }

    // Cleanup
    glfwTerminate();

    return 0;
}

// Framebuffer size callback
void framebuffer_size_callback(
    GLFWwindow* window,
    int width,
    int height
)
{
    glViewport(0, 0, width, height);
}

// Input processing
void processInput(GLFWwindow* window)
{
    if (glfwGetKey(window, GLFW_KEY_ESCAPE) == GLFW_PRESS)
    {
        glfwSetWindowShouldClose(window, true);
    }
}
```

---

# 9. まとめ

この章では、OpenGLを使用するための基本的な準備を行いました。

学習した内容は以下のとおりです。

- GLFWの初期化
- OpenGLコンテキストの設定
- ウィンドウの作成
- GLAD 2によるOpenGL関数の読み込み
- ビューポートの設定
- コールバック関数の登録
- レンダーループの作成
- ダブルバッファリング
- キーボード入力の処理
- カラーバッファのクリア
- GLFWの終了処理

これで、OpenGLを使用して描画するための基本的な準備が整いました。

コンパイルして実行すると、暗い青緑色のウィンドウが表示されるはずです。

まだ退屈な画面ですが、次の章では実際に図形を描画していきます。

---

# Attribution and License

This chapter is based on the following LearnOpenGL tutorial:

**Original work:** [LearnOpenGL - Hello Window](https://learnopengl.com/Getting-started/Hello-Window)

**Original author:** Joey de Vries

**Author's website:** https://learnopengl.com/

**Author's X:** https://twitter.com/JoeyDeVriez

**License:** [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/)

Copyright © Joey de Vries.

This chapter contains adapted example code and Japanese educational explanations based on LearnOpenGL.

Modifications and additions include:

- Updating the original GLAD initialization code for GLAD 2 compatibility.
- Adding Japanese explanations of OpenGL, GLFW, and GLAD functions.
- Reorganizing explanations for step-by-step learning.
- Adding supplementary explanations and an integrated example.

The original LearnOpenGL material and adaptations of that material remain subject to the applicable CC BY-NC 4.0 license conditions.

This repository is an independent educational project and is not officially affiliated with or endorsed by LearnOpenGL or Joey de Vries.