# 02 Hello Triangle

**対応するLearnOpenGLの章：**
[LearnOpenGL - Hello Triangle](https://learnopengl.com/Getting-started/Hello-Triangle)

---

## はじめに

この章では、ついにOpenGLの**グラフィックスパイプライン**に触れ、簡単な図形の描画をします。

### グラフィックスパイプラインについて

グラフィックスパイプラインについての詳しい説明はLearnOpenGLの原文で確認していただきたい。

グラフィックスパイプラインは3D座標を2D座標に変換するステップ、2D座標を実際のカラー付きピクセルに変換するステップ、の大きく分けるとこの2つに分割されます。

### GLSLについて

グラフィックスパイプラインの各ステップごとにGPU上で小さなプログラムを実行します。これらの小さなプログラムは**シェーダー**と呼ばれます。

シェーダーはOpenGLシェーディング言語であるGLSLで記述します。C++ではこれをテキストとして取得し、GLSLとして解釈して処理をします。

---

# 1. 頂点データの準備

ここからは、前章（01 Hello Window）で作成したウィンドウ表示のコードを土台として、三角形を描画するための処理を追加していきます。

OpenGLで図形を描画する最初のステップは、**頂点（Vertex）の座標データ**を用意し、それをGPUのメモリに送ることです。

## 1.1 正規化デバイス座標（NDC）

OpenGLでは、すべての頂点座標を **正規化デバイス座標（Normalized Device Coordinates：NDC）** と呼ばれる範囲で扱います。

NDCでは、X・Y・Zの各座標が `-1.0` から `1.0` の範囲に収まっている領域だけが画面に表示されます。

| 軸 | `-1.0` の位置 | `0.0` の位置 | `1.0` の位置 |
|---|---|---|---|
| X軸 | 画面の左端 | 中央 | 画面の右端 |
| Y軸 | 画面の下端 | 中央 | 画面の上端 |
| Z軸 | 手前側 | 中央 | 奥側 |

この範囲外にある座標はクリッピング（切り捨て）され、画面には描画されません。

## 1.2 頂点配列の定義

三角形を描画するには、3つの頂点が必要です。今回は2Dの三角形を画面中央に表示するため、Z座標はすべて `0.0f` にします。

`main()` 内で、GLADやビューポートの初期化が終わった後（レンダーループの前）に以下の配列を定義します。

**main.cpp**

```cpp
float vertices[] = {
    -0.5f, -0.5f, 0.0f, // 左下
     0.5f, -0.5f, 0.0f, // 右下
     0.0f,  0.5f, 0.0f  // 上
};
```

1つの頂点につき `x, y, z` の3つの `float` 値を持つため、合計9個の `float` 値が連続して並んでいます。

## 1.3 VBO（Vertex Buffer Object）の作成とデータ転送

CPU側（メインメモリ）にある `vertices` 配列は、そのままではGPUから高速に読み取ることができません。

そこで、**VBO（Vertex Buffer Object：頂点バッファオブジェクト）** を使ってGPUメモリ上に領域を確保し、頂点データをまとめて転送します。頂点配列の定義の後に以下を追加してください。

**main.cpp**

```cpp
unsigned int VBO;
glGenBuffers(1, &VBO);
glBindBuffer(GL_ARRAY_BUFFER, VBO);
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);
```

それぞれの関数を確認していきます。

### glGenBuffers()

```cpp
unsigned int VBO;
glGenBuffers(1, &VBO);
```

OpenGLのバッファオブジェクトを生成し、それを識別するためのID（符号なし整数）を取得します。

- 第1引数：生成するバッファの数（今回は `1`）
- 第2引数：生成されたIDを格納する変数のアドレス

### glBindBuffer()

```cpp
glBindBuffer(GL_ARRAY_BUFFER, VBO);
```

生成したVBOを、`GL_ARRAY_BUFFER` というターゲットに**バインド**（紐づけ）します。

OpenGLは状態機械（ステートマシン）として動作するため、一度バインドすると、以降 `GL_ARRAY_BUFFER` に対して行う操作はすべてこの `VBO` に適用されます。

複数のVBOを使用する場合でも、バインドするVBOを切り替えるだけでよいため、操作時には個々のVBOを意識する必要がなく、`GL_ARRAY_BUFFER`に対して同じように操作を行えます。

### glBufferData()

```cpp
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);
```

現在バインドされているバッファに対してGPU上にメモリを確保し、CPU側の配列データをコピーします。

| 引数 | 今回の値 | 意味 |
|---|---|---|
| 第1引数（target） | `GL_ARRAY_BUFFER` | 転送先のバッファターゲット。直前でバインドした `VBO` が対象になる |
| 第2引数（size） | `sizeof(vertices)` | 転送するデータのバイトサイズ |
| 第3引数（data） | `vertices` | 転送元の配列データへのポインタ |
| 第4引数（usage） | `GL_STATIC_DRAW` | GPUにデータの使われ方を伝えるヒント（メモリ配置の最適化に使用） |

第4引数（usage）には、データの更新頻度に応じて主に次の3つを使い分けます。

* **`GL_STATIC_DRAW`**：データを1度設定したら変更せず、何度も描画に使う（動かない地形や固定モデルなど）。
* **`GL_DYNAMIC_DRAW`**：データを頻繁に書き換えながら何度も描画に使う。
* **`GL_STREAM_DRAW`**：データを設定した後、数回しか描画しない（毎フレーム作り直すエフェクトなど）。

今回の三角形の頂点座標は毎フレーム変わらないため、`GL_STATIC_DRAW` を指定しています。

---

# 2. シェーダーの作成と外部ファイルからの読み込み

現代的なOpenGL（Core Profile）では、最低限 **頂点シェーダー** と **フラグメントシェーダー** の2つを自分で記述する必要があります。

LearnOpenGLの原文ではC++のソースコード内に文字列リテラルとして直接記述していますが、実用的な構成に近づけるため、ここでは**別フォルダにシェーダーファイルを配置して読み込む方式**を採用します。

## 2.1 フォルダ構成

プロジェクトのルートディレクトリに `shaders` フォルダを作成し、2つのファイルを配置します。

```text
learnopengl-study/
├── CMakeLists.txt
├── main.cpp
└── shaders/
    ├── triangle.vert
    └── triangle.frag
```

拡張子はGLSLの仕様で厳密に決まっているわけではありませんが、頂点シェーダーに `.vert`、フラグメントシェーダーに `.frag` を使うと役割が一目で分かりやすくなります。

## 2.2 頂点シェーダー（Vertex Shader）

頂点シェーダーは、入力された各頂点の座標を処理し、最終的な出力位置を決定します。

**shaders/triangle.vert**

```glsl
#version 330 core
layout (location = 0) in vec3 aPos;

void main()
{
    gl_Position = vec4(aPos.x, aPos.y, aPos.z, 1.0);
}
```

各行の意味を確認します。

- `#version 330 core`：OpenGL 3.3のCore Profileに対応したGLSLバージョン3.30を使用することを宣言します。
- `layout (location = 0) in vec3 aPos;`：入力となる頂点属性を受け取る変数です。`location = 0` という番号を割り当て、3要素のベクトル（`vec3`）として受け取ります。
- `gl_Position`：頂点シェーダーの出力先としてGLSLにあらかじめ用意されている組み込み変数です。同次座標（`vec4`）で受け取るため、4つ目の成分（W成分）に `1.0` を入れています。

## 2.3 フラグメントシェーダー（Fragment Shader）

フラグメントシェーダーは、画面上の各ピクセル（正確にはフラグメント）の最終的な色を計算します。

**shaders/triangle.frag**

```glsl
#version 330 core
out vec4 FragColor;

void main()
{
    FragColor = vec4(1.0f, 0.5f, 0.2f, 1.0f);
}
```

- `out vec4 FragColor;`：出力する色情報を格納する変数を宣言します。`out` は、その変数がシェーダーの出力に使われることを示します。
- `vec4(1.0f, 0.5f, 0.2f, 1.0f)`：RGBA形式でオレンジ色を指定しています（値は `0.0` から `1.0` の範囲）。

## 2.4 C++でシェーダーファイルを読み込む関数

別フォルダに置いた `.vert` や `.frag` を読み込むための補助関数を `main.cpp` に追加します。

まず、ファイル読み込みと文字列操作に必要な標準ヘッダーをインクルードします。

**main.cpp**

```cpp
#include <fstream>
#include <iostream>
#include <sstream>
#include <string>

#include <glad/gl.h>
#include <GLFW/glfw3.h>
```

次に、`main()` より前に読み込み関数を定義します（プロトタイプ宣言をして `main()` の後に定義しても構いません）。

**main.cpp**

```cpp
std::string loadShaderSource(const std::string& filePath)
{
    std::ifstream file(filePath);
    if (!file.is_open())
    {
        std::cout << "Failed to open shader file: " << filePath << std::endl;
        return "";
    }

    std::stringstream buffer;
    buffer << file.rdbuf();
    return buffer.str();
}
```

- `std::ifstream`：指定されたパスのファイルを開きます。
- `file.is_open()`：ファイルを開けなかった場合（パス間違いなど）にエラーメッセージを表示し、空文字列を返します。
- `file.rdbuf()`：ファイルの中身を一括で `std::stringstream` に流し込み、`buffer.str()` で `std::string` として返します。

> **実行時のディレクトリに注意**
> プログラム内で `"shaders/triangle.vert"` のように相対パスを指定する場合、**実行時のカレントディレクトリ**を基準にファイルを探します。
> プロジェクトのルートディレクトリから `./build/learnopengl-study` として実行すれば正しく読み込めますが、`cd build` してから `./learnopengl-study` を実行するとファイルが見つからずエラーになるため注意してください。

---

# 3. シェーダーのコンパイルとリンク

読み込んだGLSLコードは、実行時にOpenGLの関数を使ってコンパイルし、GPU上で実行できる形式に変換する必要があります。

## 3.1 シェーダーオブジェクトの生成とコンパイル

まず、頂点シェーダーのソースコードを読み込み、コンパイルします。以下を頂点配列の定義`float vertices[]`の前に追加します。

**main.cpp**

```cpp
std::string vertexCode = loadShaderSource("shaders/triangle.vert");
if (vertexCode.empty())
{
    glfwTerminate();
    return -1;
}
const char* vertexShaderSource = vertexCode.c_str();

unsigned int vertexShader = glCreateShader(GL_VERTEX_SHADER);
glShaderSource(vertexShader, 1, &vertexShaderSource, NULL);
glCompileShader(vertexShader);
```

### empty()

`std::string` が空かどうかを確認します。

```cpp
if (vertexCode.empty())
{
    glfwTerminate();
    return -1;
}
```

`empty()` は、文字列が空の場合に `true`、空でない場合に `false` を返します。

ここでは、読み込んだソースコードが空だった場合に、`glfwTerminate()` でGLFWを終了し、`return -1;` でプログラムを終了しています。

### c_str()

`std::string` に格納された文字列を、C言語形式の文字列（`const char*`）として取得します。

```cpp
const char* vertexShaderSource = vertexCode.c_str();
```

OpenGLのAPIはC言語ベースのため、`std::string` をそのまま渡すことができません。

そのため、`.c_str()` を使用して、OpenGLの関数が受け取れる形式にしています。

なお、`.c_str()` は文字列をコピーするのではなく、`std::string` が管理する文字列データへのポインタを返します。

### glCreateShader()

指定した種類のシェーダーオブジェクトを作成し、そのIDを返します。

```cpp
unsigned int vertexShader = glCreateShader(GL_VERTEX_SHADER);
```

シェーダーオブジェクトとは、シェーダーのソースコードやコンパイル結果などをOpenGLが管理するためのオブジェクトです。

**引数**

作成するシェーダーの種類を指定します。

- 頂点シェーダー：`GL_VERTEX_SHADER`
- フラグメントシェーダー：`GL_FRAGMENT_SHADER`
- ジオメトリシェーダー：`GL_GEOMETRY_SHADER`

**返り値**

作成されたシェーダーオブジェクトのIDを `GLuint` 型（通常は `unsigned int`）で返します。

- 成功した場合：作成されたシェーダーオブジェクトのID
- 失敗した場合：`0`

ここでは頂点シェーダーのオブジェクトを作成し、返されたIDを `vertexShader` に格納しています。

このIDを使用して、ソースコードの登録やコンパイルなどの操作を行います。

なお、この時点では、まだGLSLのソースコードは登録されていません。

### glShaderSource()

作成したシェーダーオブジェクトに、GLSLのソースコードを登録します。

```cpp
glShaderSource(vertexShader, 1, &vertexShaderSource, NULL);
```

| 引数 | 今回の値 | 意味 |
|---|---|---|
| 第1引数 | `vertexShader` | 対象となるシェーダーオブジェクトのID |
| 第2引数 | `1` | 渡すソースコード文字列の数 |
| 第3引数 | `&vertexShaderSource` | ソースコード文字列へのポインタを格納した変数のアドレス |
| 第4引数 | `NULL` | 各文字列の長さを指定する配列。`NULL` の場合はヌル終端文字列として扱う |

第3引数には、ソースコードの文字列そのものではなく、文字列へのポインタを格納した配列を渡す必要があります。

今回は文字列が1つだけなので、`&vertexShaderSource` として、そのポインタ変数のアドレスを渡しています。

なお、`glShaderSource()` は渡されたソースコードをシェーダーオブジェクトにコピーします。

### glCompileShader()

シェーダーオブジェクトに登録したGLSLのソースコードをコンパイルします。

```cpp
glCompileShader(vertexShader);
```

GLSLのソースコードは、そのままではGPUで実行できません。

そこで、`glCompileShader()` を呼び出して、GLSLのソースコードをGPUで実行できる形式へ変換する処理を行います。

コンパイルでは、GLSLの構文や変数の使い方などがチェックされ、問題があればコンパイルに失敗します。

ただし、`glCompileShader()` を呼び出しただけでは、コンパイルが成功したかどうかは分かりません。

コンパイル結果は `glGetShaderiv()` を使って確認できます。

また、コンパイルが成功しても、この時点ではシェーダーを描画に使用できません。

描画に使用するには、後ほどシェーダープログラムを作成し、コンパイル済みのシェーダーをリンクする必要があります。
## 3.2 コンパイルエラーの確認

GLSLに文法ミスがあっても、C++のコンパイル時には検知されず、実行時に何も描画されない原因になります。

そのため、コンパイルが成功したかどうかを必ず確認します。
シェーダーのコンパイル`glCompileShader(vertexShader)`後に以下を追加します。

**main.cpp**

```cpp
int success;
char infoLog[512];
glGetShaderiv(vertexShader, GL_COMPILE_STATUS, &success);
if (!success)
{
    glGetShaderInfoLog(vertexShader, 512, NULL, infoLog);
    std::cout << "ERROR::SHADER::VERTEX::COMPILATION_FAILED\n" << infoLog << std::endl;
}
```

- `glGetShaderiv()`：`GL_COMPILE_STATUS` を指定して、コンパイルの成否を `success` に取得します。
- `glGetShaderInfoLog()`：失敗していた場合、エラー内容のログを `infoLog` に取得します。

同じ手順でフラグメントシェーダーも読み込み・コンパイルします
。

**main.cpp**

```cpp
std::string fragmentCode = loadShaderSource("shaders/triangle.frag");
if (fragmentCode.empty())
{
    glDeleteShader(vertexShader);
    glfwTerminate();
    return -1;
}
const char* fragmentShaderSource = fragmentCode.c_str();

unsigned int fragmentShader = glCreateShader(GL_FRAGMENT_SHADER);
glShaderSource(fragmentShader, 1, &fragmentShaderSource, NULL);
glCompileShader(fragmentShader);

glGetShaderiv(fragmentShader, GL_COMPILE_STATUS, &success);
if (!success)
{
    glGetShaderInfoLog(fragmentShader, 512, NULL, infoLog);
    std::cout << "ERROR::SHADER::FRAGMENT::COMPILATION_FAILED\n" << infoLog << std::endl;
}
```

## 3.3 シェーダープログラムの作成とリンク

コンパイルした頂点シェーダーとフラグメントシェーダーは、単体では使用できません。

これらを1つの **シェーダープログラム（Shader Program）** にまとめてリンクします。

頂点シェーダーとフラグメントシェーダーのコンパイルとエラーの確認後に以下を追加してください。

**main.cpp**

```cpp
unsigned int shaderProgram = glCreateProgram();
glAttachShader(shaderProgram, vertexShader);
glAttachShader(shaderProgram, fragmentShader);
glLinkProgram(shaderProgram);

glGetProgramiv(shaderProgram, GL_LINK_STATUS, &success);
if (!success)
{
    glGetProgramInfoLog(shaderProgram, 512, NULL, infoLog);
    std::cout << "ERROR::SHADER::PROGRAM::LINKING_FAILED\n" << infoLog << std::endl;
}

glDeleteShader(vertexShader);
glDeleteShader(fragmentShader);
```

### glCreateProgram()

空のシェーダープログラムを作成し、そのIDを返します。

```cpp
unsigned int shaderProgram = glCreateProgram();
```

シェーダープログラムとは、複数のシェーダーを組み合わせて描画に使用するためのオブジェクトです。

- **引数**：なし
- **返り値**：作成されたプログラムのID（`GLuint` 型）。失敗した場合は `0`。

### glAttachShader()

シェーダーオブジェクトをシェーダープログラムに紐づけます。

```cpp
glAttachShader(shaderProgram, vertexShader);
glAttachShader(shaderProgram, fragmentShader);
```

| 引数 | 今回の値 | 意味 |
|---|---|---|
| 第1引数 | `shaderProgram` | 紐づけ先のプログラムのID |
| 第2引数 | `vertexShader` / `fragmentShader` | 紐づけるシェーダーのID |

- **返り値**：なし（`void` 型）

ここでは、頂点シェーダーとフラグメントシェーダーを同じプログラムに紐づけています。

### glLinkProgram()

紐づけられたシェーダーをリンクし、描画に使用できるプログラムを生成します。

```cpp
glLinkProgram(shaderProgram);
```

リンクでは、シェーダー間の入出力が適切に対応しているかなどを確認します。

- **引数**：`shaderProgram`（リンクするプログラムのID）
- **返り値**：なし（`void` 型）

### glGetProgramiv()

シェーダープログラムの状態や情報を取得します。

```cpp
glGetProgramiv(shaderProgram, GL_LINK_STATUS, &success);
```

| 引数 | 今回の値 | 意味 |
|---|---|---|
| 第1引数 | `shaderProgram` | 情報を取得するプログラムのID |
| 第2引数 | `GL_LINK_STATUS` | リンクの成功・失敗を取得する指定 |
| 第3引数 | `&success` | 結果を格納する変数のアドレス |

- **返り値**：なし（`void` 型）

リンクに成功すると `success` に `GL_TRUE`（1）、失敗すると `GL_FALSE`（0）が格納されます。

### glGetProgramInfoLog()

シェーダープログラムの情報ログを取得します。リンクに失敗した場合などに、エラーの原因を調べるために使用します。

```cpp
glGetProgramInfoLog(shaderProgram, 512, NULL, infoLog);
```

| 引数 | 今回の値 | 意味 |
|---|---|---|
| 第1引数 | `shaderProgram` | 対象となるプログラムのID |
| 第2引数 | `512` | ログを格納する配列の最大サイズ（バイト数） |
| 第3引数 | `NULL` | 実際に取得したログの長さを受け取る場所。`NULL` なら取得しない |
| 第4引数 | `infoLog` | ログを格納する文字配列 |

- **返り値**：なし（`void` 型）

取得したログは、`std::cout` を使ってコンソールに表示しています。

### glDeleteShader()

不要になったシェーダーオブジェクトを削除します。

```cpp
glDeleteShader(vertexShader);
glDeleteShader(fragmentShader);
```

リンクが成功すると、個別のシェーダーオブジェクトは不要になるため削除します。

- **引数**：削除するシェーダーオブジェクトのID
- **返り値**：なし（`void` 型）

なお、プログラムに紐づけられているシェーダーは、削除を指定してもすぐには削除されず、紐づけが解除されたときに実際に削除されます。


---

# 4. 頂点属性の設定とVAO

ここまでで「GPUへの頂点データの転送（VBO）」と「シェーダーの準備」が整いました。

しかし、OpenGLはまだ「VBOに入っている単なる数値の羅列を、どのように頂点シェーダーの入力（`aPos`）へ渡せばよいのか」を知りません。

## 4.1 VAO（Vertex Array Object）とは

**VAO（Vertex Array Object：頂点配列オブジェクト）** は、頂点属性の設定（どのVBOから、どの間隔・型でデータを取り出すか）をまとめて記録しておくためのオブジェクトです。

OpenGL 3.3の **Core Profile** では、描画時にVAOをバインドすることが**必須**となっています。VAOをバインドしていない状態では、何も描画されません。

VAOに一度設定を記録しておけば、毎フレームの描画時は「VAOをバインドするだけ」でその設定を丸ごと復元できます。

## 4.2 頂点属性の解釈を指定する（glVertexAttribPointer）

VBOのメモリ配置をOpenGLに伝える関数が `glVertexAttribPointer()` です。

今回の `vertices` 配列は、`float`（通常4バイト）が3個で1頂点（12バイト）を構成し、隙間なく並んでいます。

```text
| X (4B) | Y (4B) | Z (4B) | X (4B) | Y (4B) | Z (4B) | X (4B) | Y (4B) | Z (4B) |
|<----- 頂点0 (12B) ------>|<----- 頂点1 (12B) ------>|<----- 頂点2 (12B) ------>|
```

この配置をOpenGLに伝えるコードは以下のとおりです。

（後でVAO・VBOのバインドなどをまとめて追加するため、まだ `main.cpp` に追加する必要はありません。）

```cpp
glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 3 * sizeof(float), (void*)0);
glEnableVertexAttribArray(0);
```

`glVertexAttribPointer()` の6つの引数は初学者がつまずきやすいため、1つずつ整理します。

| 引数 | 今回の値 | 意味 |
|---|---|---|
| 第1引数（index） | `0` | 対象の頂点属性番号。頂点シェーダーの `layout (location = 0)` に対応 |
| 第2引数（size） | `3` | 1頂点あたりの要素数。`vec3` なので `3` |
| 第3引数（type） | `GL_FLOAT` | データの型。`float` 型なので `GL_FLOAT` |
| 第4引数（normalized） | `GL_FALSE` | 整数データなどを `-1.0` 〜 `1.0`（または `0.0` 〜 `1.0`）に正規化するかどうか。`GL_FLOAT` の場合は無視される |
| 第5引数（stride） | `3 * sizeof(float)` | 次の頂点データの先頭までのバイト間隔（ストライド） |
| 第6引数（pointer） | `(void*)0` | バッファ先頭からのオフセット（開始位置）。歴史的経緯によりポインタ型で渡す |

`glVertexAttribPointer()` を呼び出した時点で、`GL_ARRAY_BUFFER` に現在バインドされているVBOが、その頂点属性の参照元としてVAOに紐づけられます。

また、解釈を設定しただけでは頂点属性は無効のままになっているため、`glEnableVertexAttribArray(0)` を呼び出して `location = 0` の属性を有効化します。

## 4.3 VAO・VBOのバインド手順と解除

VAOに正しく設定を記録させるため、必ず **VAOを先にバインドしてから** VBOの転送と `glVertexAttribPointer()` を行います。

現在は、VBOの作成とデータ転送のみを実装しているため、以下のようになっていると思います。

```cpp
unsigned int VBO;
glGenBuffers(1, &VBO);
glBindBuffer(GL_ARRAY_BUFFER, VBO);
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);
```
ここにVAOの設定を加えるため、以下のように変更してください。

**main.cpp**

```cpp
unsigned int VBO, VAO;
glGenVertexArrays(1, &VAO);
glGenBuffers(1, &VBO);

// 1. まずVAOをバインドする
glBindVertexArray(VAO);

// 2. VBOをバインドし、頂点データをGPUへコピーする
glBindBuffer(GL_ARRAY_BUFFER, VBO);
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);

// 3. 頂点属性の解釈を設定し、有効化する（この設定がVAOに記録される）
glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 3 * sizeof(float), (void*)0);
glEnableVertexAttribArray(0);

// 4. バインドを解除しておく（任意だが誤操作防止に有効）
glBindBuffer(GL_ARRAY_BUFFER, 0);
glBindVertexArray(0);
```

ここで登場した各関数の役割と引数を順に確認します。

※VBOに関する説明は重複する部分があります

### 1. オブジェクトの生成（`glGenVertexArrays` / `glGenBuffers`）

OpenGLでは、VAOやVBOの実体はGPUドライバ側で管理され、C++側からは `unsigned int` 型のID（識別番号）で操作します。

* **`glGenVertexArrays(1, &VAO)`**：VAOを **1個** 生成し、割り当てられたIDを `VAO` に格納します。
* **`glGenBuffers(1, &VBO)`**：バッファオブジェクト（今回はVBOとして使用）を **1個** 生成し、IDを `VBO` に格納します。

複数まとめて生成したい場合は、第1引数に個数を指定し、第2引数に `unsigned int` の配列を渡します。

### 2. バインドによる操作対象の指定（`glBindVertexArray` / `glBindBuffer`）

OpenGLは「現在選択中（バインド中）のオブジェクトに対して処理を行う」仕組み（ステートマシン）になっています。

* **`glBindVertexArray(VAO)`**：指定した `VAO` を現在の操作対象にします。これ以降に行う `glVertexAttribPointer()` や `glEnableVertexAttribArray()` の設定は、すべてこのVAOに記録されます。
* **`glBindBuffer(GL_ARRAY_BUFFER, VBO)`**：指定した `VBO` を、`GL_ARRAY_BUFFER` という用途（ターゲット）にバインドします。`GL_ARRAY_BUFFER` は頂点データを格納するバッファ用のバインド先です。

### 3. 頂点属性の記録（`glVertexAttribPointer` / `glEnableVertexAttribArray`）

手順3で呼び出している2つの関数は4.2で解説したとおりです。VAOとVBOが両方バインドされた状態でこれらを呼ぶことで、「どのVBOのデータを、どう解釈し、どの `location` を有効にするか」がVAOにまとめて記録されます。

### 4. バインドの解除（`glBindBuffer(..., 0)` / `glBindVertexArray(0)`）

バインド関数に **`0`** を渡すと、現在のバインドを解除（何も選択していない状態）できます。

* **`glBindBuffer(GL_ARRAY_BUFFER, 0)`**：VBOのバインドを解除します。`glVertexAttribPointer()` を呼んだ時点でVBOへの参照はVAO内に登録済みのため、VAOより先にVBOのバインドを解除しても設定は失われません。
* **`glBindVertexArray(0)`**：VAOのバインドを解除します。これにより、後続の処理で別の設定を行った際に、誤ってこのVAOの設定を上書きしてしまうミスを防げます。

`glVertexAttribPointer()` を呼んだ時点で、現在 `GL_ARRAY_BUFFER` にバインドされている `VBO` との参照関係がVAO内部に記録されます。そのため、その後に `GL_ARRAY_BUFFER` のバインドを `0` で解除しても問題ありません。

---

# 5. 三角形の描画とリソースの解放

## 5.1 レンダーループへの描画処理の追加

レンダーループ内で画面をクリアした直後に、使用するシェーダープログラムとVAOを指定して描画命令を呼び出します。

**main.cpp**

```cpp
// Rendering
glClearColor(0.2f, 0.3f, 0.3f, 1.0f);
glClear(GL_COLOR_BUFFER_BIT);

// 三角形の描画
glUseProgram(shaderProgram);
glBindVertexArray(VAO);
glDrawArrays(GL_TRIANGLES, 0, 3);
```

### glUseProgram()

以降の描画処理で使用するシェーダープログラムをアクティブにします。

### glDrawArrays()

現在バインドされているVAOの情報をもとに、実際にプリミティブ（基本図形）を描画します。

| 引数 | 今回の値 | 意味 |
|---|---|---|
| 第1引数 | `GL_TRIANGLES` | 描画するプリミティブの種類（3頂点ごとに1つの三角形を構成） |
| 第2引数 | `0` | 頂点配列の開始インデックス |
| 第3引数 | `3` | 描画する頂点の個数 |

## 5.2 終了時のリソース解放

レンダーループを抜けた後、`glfwTerminate()` を呼ぶ前にOpenGL側で確保したオブジェクトを解放しておきます。

**main.cpp**

```cpp
// Cleanup
glDeleteVertexArrays(1, &VAO);
glDeleteBuffers(1, &VBO);
glDeleteProgram(shaderProgram);

glfwTerminate();
```

## 5.3 動作確認

ここまで実装できたら、プロジェクトのルートディレクトリでビルドして実行してみましょう。

```bash
cmake -S . -B build
cmake --build build
./build/learnopengl-study
```

暗い青緑色の背景の中央に、オレンジ色の三角形が表示されれば成功です。

---

# 6. EBO（Element Buffer Object）で四角形を描画する

ここからは発展編として、**EBO（Element Buffer Object：インデックスバッファオブジェクト）** を使った描画方法を学びます。

## 6.1 なぜEBOが必要なのか

OpenGLの基本的な描画単位は三角形です。そのため、四角形を描画するには2つの三角形を組み合わせます。

もし三角形2つ分の頂点をそのまま配列に書くと、以下のようになります。

```cpp
float vertices[] = {
    // 1つ目の三角形
     0.5f,  0.5f, 0.0f, // 右上
     0.5f, -0.5f, 0.0f, // 右下
    -0.5f,  0.5f, 0.0f, // 左上
    // 2つ目の三角形
     0.5f, -0.5f, 0.0f, // 右下（重複）
    -0.5f, -0.5f, 0.0f, // 左下
    -0.5f,  0.5f, 0.0f  // 左上（重複）
};
```

四角形の頂点は本来4つだけなのに、右下と左上の2頂点が重複し、合計6頂点分のメモリを消費しています。数万ポリゴンの3Dモデルになると、この重複による無駄が非常に大きくなります。

そこで、**重複のない頂点リスト（VBO）** と、**どの頂点をどの順番で結ぶかを指定する番号リスト（EBO）** に分けることで、無駄を省きます。

## 6.2 頂点データとインデックス配列

四角形を4頂点と6インデックスで定義します。

**main.cpp**

```cpp
float vertices[] = {
     0.5f,  0.5f, 0.0f, // 0: 右上
     0.5f, -0.5f, 0.0f, // 1: 右下
    -0.5f, -0.5f, 0.0f, // 2: 左下
    -0.5f,  0.5f, 0.0f  // 3: 左上
};

unsigned int indices[] = {
    0, 1, 3, // 1つ目の三角形
    1, 2, 3  // 2つ目の三角形
};
```

## 6.3 EBOの作成とVAOへの紐づけ

VBOと同様にバッファを生成し、ターゲットとして `GL_ELEMENT_ARRAY_BUFFER` を指定します。

**main.cpp**

```cpp
unsigned int VBO, VAO, EBO;
glGenVertexArrays(1, &VAO);
glGenBuffers(1, &VBO);
glGenBuffers(1, &EBO);

glBindVertexArray(VAO);

glBindBuffer(GL_ARRAY_BUFFER, VBO);
glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);

glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, EBO);
glBufferData(GL_ELEMENT_ARRAY_BUFFER, sizeof(indices), indices, GL_STATIC_DRAW);

glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 3 * sizeof(float), (void*)0);
glEnableVertexAttribArray(0);

glBindBuffer(GL_ARRAY_BUFFER, 0);
// 注意：VAOがバインドされている間にEBOをアンバインドしてはいけない
glBindVertexArray(0);
```

> **EBOのアンバインドに関する重要な注意点**
> VAOは、`GL_ELEMENT_ARRAY_BUFFER` に対するバインド・アンバインドの操作そのものを記憶します。
> そのため、`glBindVertexArray(0)` より前に `glBindBuffer(GL_ELEMENT_ARRAY_BUFFER, 0)` を呼んでしまうと、VAOからEBOの紐づけが解除され、描画できなくなります。

## 6.4 glDrawElements()による描画

EBOを使う場合は、`glDrawArrays()` の代わりに `glDrawElements()` を使用します。

**main.cpp**

```cpp
glUseProgram(shaderProgram);
glBindVertexArray(VAO);
glDrawElements(GL_TRIANGLES, 6, GL_UNSIGNED_INT, 0);
```

| 引数 | 今回の値 | 意味 |
|---|---|---|
| 第1引数 | `GL_TRIANGLES` | 描画するプリミティブの種類 |
| 第2引数 | `6` | 描画に使用するインデックスの数（三角形2つ分） |
| 第3引数 | `GL_UNSIGNED_INT` | インデックス配列の型（`unsigned int`） |
| 第4引数 | `0` | EBO内のオフセット |

終了時には `glDeleteBuffers(1, &EBO);` も忘れずに追加してください。

## 6.5 ワイヤーフレームモードで見てみる

四角形が本当に2つの三角形で構成されているかを確認するには、ポリゴンの描画モードをワイヤーフレームに切り替えます。

レンダーループの前などに以下の1行を追加してみてください。

```cpp
glPolygonMode(GL_FRONT_AND_BACK, GL_LINE);
```

- 第1引数：`GL_FRONT_AND_BACK`（三角形の表と裏の両方に適用）
- 第2引数：`GL_LINE`（輪郭線のみで描画）

通常の塗りつぶし表示に戻したい場合は、`GL_FILL` を指定します。

```cpp
glPolygonMode(GL_FRONT_AND_BACK, GL_FILL);
```

---

# 7. 完成コード

ここまでの内容をまとめた、外部シェーダーファイルを使って**基本の三角形を描画する完成コード**です。

**shaders/triangle.vert**

```glsl
#version 330 core
layout (location = 0) in vec3 aPos;

void main()
{
    gl_Position = vec4(aPos.x, aPos.y, aPos.z, 1.0);
}
```

**shaders/triangle.frag**

```glsl
#version 330 core
out vec4 FragColor;

void main()
{
    FragColor = vec4(1.0f, 0.5f, 0.2f, 1.0f);
}
```

**main.cpp**

```cpp
#include <fstream>
#include <iostream>
#include <sstream>
#include <string>

#include <glad/gl.h>
#include <GLFW/glfw3.h>

// Function declarations
void framebuffer_size_callback(GLFWwindow* window, int width, int height);
void processInput(GLFWwindow* window);
std::string loadShaderSource(const std::string& filePath);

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

    // Build and compile shader program
    std::string vertexCode = loadShaderSource("shaders/triangle.vert");
    std::string fragmentCode = loadShaderSource("shaders/triangle.frag");
    if (vertexCode.empty() || fragmentCode.empty())
    {
        glfwTerminate();
        return -1;
    }

    const char* vertexShaderSource = vertexCode.c_str();
    const char* fragmentShaderSource = fragmentCode.c_str();

    // Vertex shader
    unsigned int vertexShader = glCreateShader(GL_VERTEX_SHADER);
    glShaderSource(vertexShader, 1, &vertexShaderSource, NULL);
    glCompileShader(vertexShader);

    int success;
    char infoLog[512];
    glGetShaderiv(vertexShader, GL_COMPILE_STATUS, &success);
    if (!success)
    {
        glGetShaderInfoLog(vertexShader, 512, NULL, infoLog);
        std::cout << "ERROR::SHADER::VERTEX::COMPILATION_FAILED\n" << infoLog << std::endl;
    }

    // Fragment shader
    unsigned int fragmentShader = glCreateShader(GL_FRAGMENT_SHADER);
    glShaderSource(fragmentShader, 1, &fragmentShaderSource, NULL);
    glCompileShader(fragmentShader);

    glGetShaderiv(fragmentShader, GL_COMPILE_STATUS, &success);
    if (!success)
    {
        glGetShaderInfoLog(fragmentShader, 512, NULL, infoLog);
        std::cout << "ERROR::SHADER::FRAGMENT::COMPILATION_FAILED\n" << infoLog << std::endl;
    }

    // Link shaders
    unsigned int shaderProgram = glCreateProgram();
    glAttachShader(shaderProgram, vertexShader);
    glAttachShader(shaderProgram, fragmentShader);
    glLinkProgram(shaderProgram);

    glGetProgramiv(shaderProgram, GL_LINK_STATUS, &success);
    if (!success)
    {
        glGetProgramInfoLog(shaderProgram, 512, NULL, infoLog);
        std::cout << "ERROR::SHADER::PROGRAM::LINKING_FAILED\n" << infoLog << std::endl;
    }

    glDeleteShader(vertexShader);
    glDeleteShader(fragmentShader);

    // Set up vertex data and buffers, and configure vertex attributes
    float vertices[] = {
        -0.5f, -0.5f, 0.0f, // Left
         0.5f, -0.5f, 0.0f, // Right
         0.0f,  0.5f, 0.0f  // Top
    };

    unsigned int VBO, VAO;
    glGenVertexArrays(1, &VAO);
    glGenBuffers(1, &VBO);

    glBindVertexArray(VAO);

    glBindBuffer(GL_ARRAY_BUFFER, VBO);
    glBufferData(GL_ARRAY_BUFFER, sizeof(vertices), vertices, GL_STATIC_DRAW);

    glVertexAttribPointer(0, 3, GL_FLOAT, GL_FALSE, 3 * sizeof(float), (void*)0);
    glEnableVertexAttribArray(0);

    glBindBuffer(GL_ARRAY_BUFFER, 0);
    glBindVertexArray(0);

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

        glUseProgram(shaderProgram);
        glBindVertexArray(VAO);
        glDrawArrays(GL_TRIANGLES, 0, 3);

        // Swap buffers
        glfwSwapBuffers(window);
    }

    // Cleanup
    glDeleteVertexArrays(1, &VAO);
    glDeleteBuffers(1, &VBO);
    glDeleteProgram(shaderProgram);

    glfwTerminate();

    return 0;
}

// Load GLSL source code from a file
std::string loadShaderSource(const std::string& filePath)
{
    std::ifstream file(filePath);
    if (!file.is_open())
    {
        std::cout << "Failed to open shader file: " << filePath << std::endl;
        return "";
    }

    std::stringstream buffer;
    buffer << file.rdbuf();
    return buffer.str();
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

# 8. まとめ

この章では、OpenGLのグラフィックスパイプラインを通じて最初の図形を描画しました。

学習した内容は以下のとおりです。

- 正規化デバイス座標（NDC）の仕組み
- VBO（Vertex Buffer Object）によるGPUへの頂点データ転送
- GLSLによる頂点シェーダーとフラグメントシェーダーの記述
- 外部フォルダからのシェーダーファイル読み込み
- シェーダーのコンパイル、エラー確認、シェーダープログラムのリンク
- VAO（Vertex Array Object）と `glVertexAttribPointer()` による頂点属性の設定
- `glDrawArrays()` による三角形の描画
- EBO（Element Buffer Object）と `glDrawElements()` によるインデックス描画
- ワイヤーフレームモードへの切り替え

三角形を1つ表示するだけでも多くの手順が必要になりますが、ここで学んだ **VBO・VAO・シェーダープログラム** の仕組みは、今後複雑な3Dモデルを描画する際にもそのまま土台になります。

次の章では、シェーダーの仕組みをより深く掘り下げていきます。

---

# Attribution and License

This chapter is based on the following LearnOpenGL tutorial:

**Original work:** [LearnOpenGL - Hello Triangle](https://learnopengl.com/Getting-started/Hello-Triangle)

**Original author:** Joey de Vries

**Author's website:** https://learnopengl.com/

**Author's X:** https://twitter.com/JoeyDeVriez

**License:** [Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)](https://creativecommons.org/licenses/by-nc/4.0/)

Copyright © Joey de Vries.

This chapter contains adapted example code and Japanese educational explanations based on LearnOpenGL.

Modifications and additions include:

- Updating the original GLAD initialization code for GLAD 2 compatibility.
- Loading GLSL shader source files from an external `shaders/` directory instead of inline string literals.
- Adding Japanese explanations of OpenGL buffers, shaders, and vertex attributes.
- Reorganizing explanations for step-by-step learning and providing an integrated example.

The original LearnOpenGL material and adaptations of that material remain subject to the applicable CC BY-NC 4.0 license conditions.

This repository is an independent educational project and is not officially affiliated with or endorsed by LearnOpenGL or Joey de Vries.