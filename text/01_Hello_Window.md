# 01 Hello Window
【[LearnOpenGL対応ページ](https://learnopengl.com/Getting-started/Hello-Window) 】

---

###　まえおき

この章ではウィンドウを作成します。

学び始める前に、LearnOpenGLでは古いGLADの形式として、
```
#include <glad/glad.h>
```
や
```
gladLoadGLLoader(
    reinterpret_cast<GLADloadproc>(glfwGetProcAddress)
);
```
といったコードが出てくることがありますが、
今回はGLAD 2を使用しているため、
```
#include <glad/gl.h>
```
```
gladLoadGL(
    reinterpret_cast<GLADloadfunc>(glfwGetProcAddress)
);
```
を使用します。

---

##　1.GLFW

### 1.1 初期設定

ではまず、main.cppファイルを作成します。次にGLFWを稼働させることができるか見てみましょう。
早速、現環境とLearnOpenGLでの環境が違うことに注意が必要です。GLAD 2とGLFWをincludeします。
`main.cpp`
```
#include <iostream>

#include <glad/gl.h>
#include <GLFW/glfw3.h>
```

GLFWウィンドウをインスタンス化するメイン関数を作成します。
`main.cpp`
```
int main()
{
    glfwInit(); // 初期化
    glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);
    glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);
    glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);
    //glfwWindowHint(GLFW_OPENGL_FORWARD_COMPAT, GL_TRUE);
  
}
```
`glfwInit();`

は初期化。GLFWライブラリを使うための準備です。

`glfwWindowHint(GLFW_CONTEXT_VERSION_MAJOR, 3);`
`glfwWindowHint(GLFW_CONTEXT_VERSION_MINOR, 3);`

glfwWindowHint()はこれから作るウィンドウやOpenGLの環境に対する設定を指定する関数。

上記の2行で下限のメジャーバージョンとマイナーバージョンを指定しています。つまり「OpenGL3.3以上を使用する」ということを表しています。

`glfwWindowHint(GLFW_OPENGL_PROFILE, GLFW_OPENGL_CORE_PROFILE);`

はOpenGLの機能をどのモードで使用するかを指定しています。コアプロファイル (GLFW_OPENGL_CORE_PROFILE)は古い非推奨の機能をすべて削除し、現代的で高速な機能だけを使えるようにしたモードです。逆に言えば古き良きOpenGLが使えません。

`//glfwWindowHint(GLFW_OPENGL_FORWARD_COMPAT, GL_TRUE);`

はmacOSでOpenGL 3.3以降を動かすために必要な設定ですので、必要に応じてコメントを外して有効にしてください。
<br>
この段階でコンパイルが通るか確認してください。通らなければGLFWが正しく読み込めていない可能性があります。

---

### 1.2 ウィンドウの作成

次にウィンドウオブジェクトを作成します。現在のコードのmain文の末尾に追加していきます。
`main.cpp`
```
GLFWwindow* window = glfwCreateWindow(800, 600, "LearnOpenGL", NULL, NULL);
if (window == NULL)
{
    std::cout << "Failed to create GLFW window" << std::endl;
    glfwTerminate();
    return -1;
}
glfwMakeContextCurrent(window);
```

`GLFWwindow* window = glfwCreateWindow(800, 600, "LearnOpenGL", NULL, NULL);`

はglfwCreateWindow()で新しいウィンドウを作り、それを操作するためのポインタを window という変数に受け取っています。
glfwCreateWindow(横幅, 高さ, 名前, フルスクリーン表示にする場合のモニター指定, 別のウィンドウとOpenGLのリソースを共有する際の指定) という形で指定します。今回は800×600のLearnOpenGLという名前のウィンドウを作成します。


`if文`

指定したOpenGLのバージョン（3.3）にPCが対応していない場合など、何らかの理由でウィンドウの作成に失敗するとglfwCreateWindow は NULL を返します。そのため、if文の処理は作成に失敗したときのエラー処理です。

`glfwMakeContextCurrent(window);`

OpenGLは「今どのウィンドウに対して描画命令を送るか」という状態（コンテキスト）を内部で持っています。glfwMakeContextCurrent(window) を呼ぶことで、「これから実行するOpenGLの命令は、さっき作ったこの window に対して行ってね」と指定（アクティブ化）しています。

## 2.GLAD
`main.cpp`
```
if (!gladLoadGL((GLADloadfunc)glfwGetProcAddress))
{
    std::cout << "Failed to initialize GLAD" << std::endl;
    return -1;
}    
```

`gladLoadGL((GLADloadfunc)glfwGetProcAddress)`
glfwGetProcAddress は、OpenGLの関数のアドレスを取得する関数。関数のアドレスはOSやドライバなどの環境によって異なります。
(GLADloadfunc) は、GLADが受け取る関数ポインタの型に合わせるための型キャスト。
gladLoadGL() は、GLADの初期化関数。読み込みに成功するとOpenGLのバージョンを表す値、失敗すると0を返します。

if文の中身はエラー処理です。

## 3.ビューポート
ウィンドウサイズとは別にレンダリングのサイズを設定する必要があります。
ただ宣言するだけではなく、ユーザーがウィンドウのサイズを変更した瞬間にビューポートサイズも変更できるようにしましょう。

まずは**main文より前**の位置に以下の関数を定義していきます。
※main文より後に定義する場合、main文より前にプロトタイプ宣言をする必要があります。また、ヘッダーファイルを新たに作成し、そちらで定義してincludeしてもよいです。
`main.cpp`
```
void framebuffer_size_callback(GLFWwindow* window, int width, int height)
{
    glViewport(0, 0, width, height);
}
```
`framebuffer_size_callback()`
ウィンドウの描画領域（フレームバッファ）のサイズが変更されたときに呼び出されるコールバック関数。

`glViewport()`
OpenGLが描画する領域（ビューポート）を設定する関数。第一引数と第二引数がウィンドウの左下隅の位置を設定。第三引数と第四引数がビューポートの幅と高さをピクセル単位で設定。

しかし、これらはあくまでmain文の外に定義された関数にすぎません。ウィンドウサイズが変更されたらGLFWにこの関数を呼び出すように、登録する必要があります。main文末尾にこの関数を追加してください。
`main.cpp`
```
 glfwSetFramebufferSizeCallback(window, framebuffer_size_callback);
```
`glfwSetFramebufferSizeCallback(window, framebuffer_size_callback);`
ウィンドウの描画領域のサイズが変更されたときに実行する関数を、GLFWに登録する処理。`GLFWwindow* window = ...`で定義したwindowが監視対象で、`framebuffer_size_callback`を実行という登録。

## 4.エンジン起動！
描画して一瞬で終了しないように、画面の更新とイベントの処理を繰り返すレンダーループを作成します。main文の末尾に次の処理を追加します。
`main.cpp`
```
while(!glfwWindowShouldClose(window))
{
    glfwSwapBuffers(window);
    glfwPollEvents();    
}
```
`glfwWindowShouldClose()`
GLFW にウィンドウを閉じるよう指示されているかどうかフラグの状態を確認する関数。
false → ループを続ける
true → ループを終了する

`glfwSwapBuffers()`
画面に表示するバッファを切り替える関数。
OpenGLでは、一般的にダブルバッファリングという仕組みを使います。
現在画面に表示されている画像は「フロントバッファ」に、
次に表示する画像を描画して一時的に持っておくのが「バックバッファ」です。
すべてのレンダリングコマンドが完了したら、バックバッファをフロントバッファに切り替えることで、画面全体が同時に更新されるようにしています。


`glfwPollEvents()`
キーボード入力やマウス移動イベントなど、トリガーされたイベントの有無を確認し、ウィンドウ状態を更新し、対応する関数を呼び出します。
現時点の場合、ウィンドウのサイズが変更されると、glfwPollEvents() によるイベント処理の中で、登録した framebuffer_size_callback が呼び出されます。


## 5.最後に
レンダリングループを終了したら、GLFWに割り当てられたすべてのリソースをきちんとクリーンアップ・削除し、GLFWの後片付けをしましょう。main文の末尾、while文の外に以下を追加してください。
`main.cpp`
```
glfwTerminate();
return 0;
```
`glfwTerminate()`
GLFWが使用していたリソースを解放する関数です。

ようやくこれで準備が整ったのでコンパイルして起動してみましょう。退屈で退屈な黒い画像が起動すれば成功です。


## 6.インプット
ウィンドウが表示できたので、ユーザーがエスケープキーを押したら終了するようにしてみましょう。
以下の関数をframebuffer_size_callback()と同様、**main文よりも前**に定義します。
`main.cpp`
```
void processInput(GLFWwindow *window)
{
    if(glfwGetKey(window, GLFW_KEY_ESCAPE) == GLFW_PRESS)
        glfwSetWindowShouldClose(window, true);
}
```

`glfwGetKey()`
指定したキーの現在の状態を取得する関数。戻り値は以下の2つ。
・GLFW_PRESS：キーが押されている
・GLFW_RELEASE：キーが押されていない
第一引数はキー入力を確認する対象、第二引数は指定するキー。
つまり、windowがESCキーが押されているかを調べています。

`glfwSetWindowShouldClose()`
ウィンドウを閉じるべきかどうかを示すフラグを設定する関数。
第一引数はフラグを設定する対象、第二引数はフラグの設定する状態。
フラグをtrueにすると以前設定したレンダーループwhile(!glfwWindowShouldClose(window))の条件式がfalseとなり、ループが終了します。


ではレンダリングループ内で関数を呼び出しましょう。**while文の中**で以下を追加してください。
`main.cpp`
```
 processInput(window);
```
これによりエスケープキーが押されたかどうかを毎フレーム確認できます。是非`ESCAPE`の部分を自由に変えてアプリケーションを任意のキーボード入力で終了させることができることを確認してみてください。これだけで退屈な黒い画面を制御できてる感がでてきます。

## 7.レンダリング
OpenGLで描画を行う際には、通常、各フレームの最初に画面をクリアする必要があります。

これは、前のフレームで描画した内容が残ってしまうのを防ぐためです。画面をクリアせずに新しい描画を行うと、以前の描画結果が意図せず残る可能性があります。
レンダーループ**while文の中**に以下のレンダリングコマンドを追加しましょう。
`main.cpp`
```
glClearColor(0.2f, 0.3f, 0.3f, 1.0f);
glClear(GL_COLOR_BUFFER_BIT);
```
`glClearColor`
画面をクリアするときに使用する色を設定する関数。
4つの引数は、それぞれRGBA（赤・緑・青・アルファ値）を表します。
各値は 0.0 ～ 1.0 の範囲で指定します。
今回は、暗い青緑色を設定しています。

なお、glClearColor() はクリア色を設定するだけで、実際に画面をクリアするわけではありません。

`glClear()`
指定したバッファをクリアする関数です。
GL_COLOR_BUFFER_BIT は、**カラーバッファ**（各ピクセルの色情報を保持する領域）をクリアするよう指定する定数です。
また、ここでクリアするのはバックバッファです。

上記のレンダリングコマンドを追加したレンダーループを以下のように整理しておくとわかりやすいかもしれません。
```
    // render loop
    while(!glfwWindowShouldClose(window))
    {   
        // check and call events
        glfwPollEvents();

        // input
        processInput(window);

        // rendering commands
        glClearColor(0.2f, 0.3f, 0.3f, 1.0f);
        glClear(GL_COLOR_BUFFER_BIT);

        // swap the buffers
        glfwSwapBuffers(window);    
    }
```

これで今回の章はおしましです。お疲れさまでした！
コンパイルして、実行すると暗い青緑色の画面が出てきます。まだ退屈ですね。