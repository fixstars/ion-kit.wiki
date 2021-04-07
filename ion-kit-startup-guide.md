# 目次

[[_TOC_]]

# ION
ION F/WとはBuilding Block（後述するようにこれは`Halide::Generator`）の上にグラフ構造を導入するためのF/W.  

ここでは [fixstars/ion-kit](https://github.com/fixstars/ion-kit)を利用するに際に必要になる各種情報を, 同リポジトリに含まれているサンプルコードを例に説明していく.   
IONでは構築したグラフの実行形式に2種類存在する.  

- JIT  
  `Halide::realize`によって実行
- AOT  
  `Halide::Module::compile`により一度コンパイル済みのグラフを出力し, 別のソースファイルからコンパイル済みのグラフを実行する形式

※Halideに詳しい人はより分かりやすい説明が書けるかも？

# JIT形式
[test/simple_graph_jit.cc](https://github.com/fixstars/ion-kit/blob/master/test/simple_graph_jit.cc)を例にIONの使い方の基本を説明する.

## Building Blockの定義
まずBuilding Block（以下BB）と呼ばれているクラスを定義する必要がある.  

BBとは実装上は, [ion/block.h](https://github.com/fixstars/ion-kit/blob/master/include/ion/block.h)にある通り [`Halide::Generator`](https://halide-lang.org/docs/_generator_8h.html)のalias templateとなっていて, BBを定義する際は`class Derived : public ion::BuildingBlock<Derived>`というようなクラスを実装する.  
例えば, 今回の例では [test/test-bb.h](https://github.com/fixstars/ion-kit/blob/master/test/test-bb.h) で定義れている`Producer`, `Comsumer`がBBとなる.  
BBの内部の実装に関しては, [`Halide::Generator`に関する公式のチュートリアル](https://halide-lang.org/tutorials/tutorial_lesson_15_generators.html)や[`Halide::Generator`のDetailed Description](https://halide-lang.org/docs/_generator_8h.html)などを参照（ここでは割愛）.

### `Input`/`Output`/`GeneratorParam`
基本的にBBが持つメンバ変数は以下,

- [`Halide::Internal::GeneratorBase::Input<T>`](https://halide-lang.org/docs/class_halide_1_1_generator_input.html)  
    BBの入力
    ```cpp
    template<typename T>
    using Halide::Internal::GeneratorBase::Input = GeneratorInput<T>;
    ```
- [`Halide::Internal::GeneratorBase::Output<T>`](https://halide-lang.org/docs/class_halide_1_1_generator_output.html)  
    BBの出力
    ```cpp
    template<typename T>
    using Halide::Internal::GeneratorBase::Output = GeneratorOutput<T>;
    ```
- [`Halide::GeneratorParam<T>`](https://halide-lang.org/docs/class_halide_1_1_generator_param.html#details)  
  BBをパラメタライズするために利用
  > GeneratorParam is a templated class that can be used to modify the behavior of the Generator **at code-generation time**.

注意するべきこととしては, `Input`/`Output`の定義順序は重要という点.  
以下ドキュメントとチュートリアルより引用.

> Note that the Inputs and Outputs will appear in the C function call in the order they are declared. 

> // They'll appear in the signature of our generated  
  // function in the same order as we declare them.

一方, `GeneratorParam`に関しては順序は無関係. 
 
> GeneratorParams are always referenced by name, not position, so their order is irrelevant.

### BBの実装例
以上を踏まえた上で実装例として`Producer`/`Comsumer`の定義を以下に示す.

```cpp
class Producer : public ion::BuildingBlock<Producer> {
public:
    // Inputがないので入力はなく, 出力が一つある
    Output<Halide::Func> output{"output", Int(32), 2};
    // 以下はコンパイル時のパラメータ
    GeneratorParam<std::string> string_param{"string_param", "string value"};
    GeneratorParam<int32_t> v{"v", 42};
    void generate() { /* 略 */ }
    void schedule() { /* 略 */ }
private:
    Halide::Var x, y;
};
// test_producerを登録する
ION_REGISTER_BUILDING_BLOCK(Producer, test_producer);

class Consumer : public ion::BuildingBlock<Consumer> {
public:
    Input<Halide::Func> input{"input", Int(32), 2};
    Input<int32_t> desired_min0{"desired_min0", 0};
    Input<int32_t> desired_extent0{"desired_extent0", 0};
    Input<int32_t> desired_min1{"desired_min1", 0};
    Input<int32_t> desired_extent1{"desired_extent1", 0};
    Input<int32_t> v{"v", 1};

    Output<int> output{"output"};
    void generate() { /* 略 */ }
    void schedule() {}
private:
    Halide::Var x, y;
};
// test_consumerを登録する
ION_REGISTER_BUILDING_BLOCK(Consumer, test_consumer);
```

`ION_REGISTER_BUILDING_BLOCK`の部分は, BBのインスタンスを実際に作成する時のために必要.  
（もう少し詳述すれば, IONにおいて`Halide::Pipeline`を作成する処理である[`ion::Builder::build`](https://github.com/fixstars/ion-kit/blob/master/src/builder.cc#L213-L382)内で, `Halide::Internal::GeneratorRegistry::enumerate`で登録されている名前を列挙したり, `Halide::Internal::GeneratorRegistry::create`でインスタンスを作成するために必要ということ） 

## グラフの定義
### Node
Node(`ion::Node`)はIONで作成される計算グラフのノードであり, BBと一対一に対応しているクラスで, Nodeインスタンスの作成は原則`ion::Builder::add`経由で行われる.  

Nodeは名前, id, 複数のPort(`ion::Port`)やParam(`ion::Param`)などを持ち, BBとの関係性は（厳密ではないかもしれないがイメージとしては）以下の通り.

| Node | BB |
| - | - | 
| Port | `Input`/`Output` |
| Param | `GeneratorParam`|

### Port
Portは名前, 紐づいているNodeのidを持っていて, BBの`Input`/`Output`に対応しているクラスとなっている.  
Portには特定のNodeに紐づいているか（有効なNode idが設定されているか）そうでないかの種別があり, 前者の状態を**bounded**, 後者の状態を**unobounded**と呼んでいる（公式な名称ではなく, 内部実装のコメントではそうなっている）.  

- `ion::Node::operator[]`とは?  
    <details>
  後述する実装例などでは, `n["output"]`のようにNode `n`の`"output"`という名前のPortを取得しているような記述が出てくる. 実装上（[ion/node.h#L91-L98](https://github.com/fixstars/ion-kit/blob/master/include/ion/node.h#L91-L98)）は,  
    ```cpp
    Port operator[](const std::string& key) {
        return Port(key, impl_->id);
    }
    ```  
    のようになっており, `n["output"]`では`"output"`という名前のNode `n`に紐づいた（bounded）Portのインスタンスを作成している.  
    従って, Nodeは, そのNodeに対応するBBの`Output`に対応するPortは所有しているわけではない.  
    </details>
### PortMap
JITの場合に, Portに対して実際の入力値を与えたり, 出力のバッファを対応付けたりするためのテーブル（のようなもの）.

```cpp
/**
 * PortMap is used to assign actual value to the port input.
 */
class PortMap {
```

今回の`Producer`/`Consumer`の例では, `Consumer`の入力Portと出力Portに対して以下のように設定している.

[test/simple_graph_jit.cc#L19-L27](https://github.com/fixstars/ion-kit/blob/master/test/simple_graph_jit.cc#L19-L27)
```cpp
PortMap pm;
// Consumerの入力Port(unbounded)に対して入力値を与える
pm.set(min0, 0);
pm.set(extent0, 2);
pm.set(min1, 0);
pm.set(extent1, 2);
pm.set(v, 1);

// Consumerの出力Port(bounded)に出力バッファrを対応付ける
Halide::Buffer<int32_t> r = Halide::Buffer<int32_t>::make_scalar();
pm.set(n["output"], r);
```

このように設定したPortMapを`Builder::run`へ渡すことで, 設定した入力値で動作し出力は設定したバッファに書き込まれる.

---

#### 少し詳しい話

<details>
<summary> Port/PortMapの仕組み </summary>

実際にはboundedなのかunbounded, `Halide::Buffer<T>`なのかどうかで`PortMat::set`の挙動は異なる.  
PortMapは以下のデータを管理している.

```cpp
// (Port名, Halide::Expr)のkey, valueペア
// unbounded PortとHalide::Paramが対応する場合
std::unordered_map<std::string, Halide::Expr> param_expr_; 
// (Port名, Halide::Func)のkey, valueペア
// unbounded PortとHalide::ImageParamが対応する場合
std::unordered_map<std::string, Halide::Func> param_func_; 
// ((node id, Port名), 出力バッファの配列)のkey, valueペア
std::unordered_map<std::tuple<std::string, std::string>, 
std::vector<Halide::Buffer<>>> output_buffer_; 
// Halide::Paramとその値の対応関係
Halide::ParamMap param_map_; 
```

`PortMap::set`で追加した時, Portやそれに対応している値によって以下のように扱いが異なる.

- boundedなPortの場合  
  `output_buffer_`に指定した`Halide::Buffer<>`が追加される
- unboundedなPortで`Halide::Param<T>`(スカラー値)の場合  
  `param_map_`に`Halide::Param<T>`とその値との対応関係が追加される 
  `param_expr_`にPort名と, そのPortに対応する`Halide::Expr`との対応関係が追加される
- unboundedなPortで`Halide::ImageParam<T>`の場合  
  `param_map_`に`Halide::ImageParam<T>`とその値(`Halide::Buffer<T>`)との対応関係が追加される
  `param_expr_`にPort名と, そのPortに対応する`Halide::Func`との対応関係が追加される

従って, `Producer`/`Consumer`の例の場合, PortMapを設定した後は以下の図のようになっている.

<img src="uploads/2c72d0481c22c34603af67c3da9a6837/port_map.png" width=700>

このPortMapを`Builder::run(const ion::PortMap&)`に渡せば, その内部で以下のように[`Halide::Pipeline::realize(RealizationArg, const Target&, const ParamMap&)`](https://halide-lang.org/docs/class_halide_1_1_pipeline.html#a6edb25724124f07fc7ec0a0b24d04d60)を呼ぶ.  

[src/builder.cc#L166-L169](https://github.com/fixstars/ion-kit/blob/master/src/builder.cc#L166-L169)
```cpp
void Builder::run(const ion::PortMap& pm) {
    auto p = build(pm, &outputs_); // pはHalide::Pipeline
    return p.realize(Halide::Realization(outputs_), target_, pm.get_param_map());
}
```

ここで,

> Evaluate this Pipeline into an existing allocated buffer or buffers.

とある通り, この場合は`outputs_`という既存のバッファに対して`Halide::Pipeline`が評価される.  
この時に, `Halide::Pipeline::realize`に渡される, `outputs_`がPortMapの管理している`output_buffer_`であり, `pm.get_param_map()`が`param_map_`である.  
今回の例の場合は, `output_buffer_`の中身は`Halide::Buffer<int32_t> r`であり, 
`param_map_`は, `min0`, `extent0`, `min1`, `extent1`, `v`が保持している`Halide::Param`とその値の対応関係であったので, 指定した入力値に対して`r`に出力されるという仕組み.

</details>

---

```cpp
void Builder::run(const ion::PortMap& pm) {
    auto p = build(pm, &outputs_);
    return p.realize(Halide::Realization(outputs_), target_, pm.get_param_map());
}
```

### Param
Paramは実質的にはkey, valueペアであり, `GeneratorParam`の名前と値に対応しており, `Builder::builder`内部で`BuildingBlock::set_generator_param_values`に渡す`Halide::Internal::GeneratorParamsMap`の作成時になどに使用される（[builder.cc#L234-L238](https://github.com/fixstars/ion-kit/blob/master/src/builder.cc#L234-L238)）.

### グラフの作成例
例として [test/simple_graph_jit.cc](https://github.com/fixstars/ion-kit/blob/master/test/simple_graph_jit.cc)の場合を以下に示す.

```cpp
// ConsumerのInputのうちdesired_min0, desired_extent0, desired_min1, desired_extent1, v
// に対応するPort
Port min0{"min0", t}, extent0{"extent0", t}, min1{"min1", t}, extent1{"extent1", t}, v{"v", t};

// ProducerのGeneratorParamのvに対応するParam
Param v41{"v", "41"};

// Builder作成
Builder b;
b.set_target(Halide::get_host_target());

// Node作成 
Node n;
// Builder::addへはION_REGISTER_BUILDING_BLOCKで指定した名前と同一のものを渡す
// Paramの追加はNode::set_param
n = b.add("test_producer").set_param(v41);
// Portの追加はNode::operator()
n = b.add("test_consumer")(n["output"], min0, extent0, min1, extent1, v);
```

Nodeの作成は`Builder::add`で行うが, その時に渡す引数の文字列は`ION_REGISTER_BUILDING_BLOCK`で登録した名前と同一のものである必要があり, BBとの対応関係はこの名前で取られる. コメントの繰り返しになるが, NodeへのParamの追加は`Builder::set_param`へ`ion::Param`のインスタンスを渡すことで, Portの追加は`Builder::operator()`へ`ion::Port`のインスタンスを渡すことで行う.

以上のことを踏まえ, 今回作成したグラフを段階的にイメージ図で再度説明する.

- グラフ概略図  

![image](uploads/9855a209d1e47f732cde1bbdb90c2a5c/image.png)

### 実行

これまで作成したグラフの実行は, 入力値と出力バッファを設定したPortMapを`Builder::run`へ渡すことで（グラフのコンパイルと`Halide::Pipeline`の評価）行われる.  

[test/simple_graph_jit.cc#L29](https://github.com/fixstars/ion-kit/blob/master/test/simple_graph_jit.cc#L29)
```cpp
    b.run(pm);
```

内部の仕組みについては 参照.

# AOT形式
グラフの作成まではJITの場合と同様であるため省略.  

AOTでは`Builder::run`で実行する代わりに, `Builder::compile`に出力ファイル名を渡すと, 最終的に`Halide::Module::compile`が呼ばれ, `simple_graph.h`というヘッダファイルが生成される.

[test/simple_graph_compile.cc#L17](https://github.com/fixstars/ion-kit/blob/master/test/simple_graph_compile.cc#L17)
```cpp
b.compile("simple_graph");
```

グラフの実行の方法は [test/simple_graph_run.cc](https://github.com/fixstars/ion-kit/blob/master/test/simple_graph_run.cc) にある通りで, 生成された`simple_graph.h`をインクルードし, `simple_graph`を実行する.  
JITではPortMapを利用して入力値や出力先を設定していたのに対して, AOTでは`simple_graph`の引数としてそれらを渡す.

```cpp
#include "simple_graph.h"
int main()
{
    Buffer<int32_t> out = Buffer<int32_t>::make_scalar();
    return simple_graph(2, 2, 0, 0, 1, out);
}
```

# External Function 
Halideの枠組み外の関数を利用する仕組みで, `Func::define_extern`を使用して, 当該`Func`へ外部の定義を設定する.  

- `Func::define_extern()`の説明  
    > This lets you define a Func that represents an external pipeline stage. You can, for example, use it to wrap a call to an extern library such as fftw.

実は`Consumer`でも使用されていて, 下記では`consume`というC++関数を呼び出している.  

[test/test-bb.h#L38-L42](https://github.com/fixstars/ion-kit/blob/master/test/test-bb.h#L38-L42)
```cpp
// External Function向けの引数リスト
std::vector<ExternFuncArgument> params{in, desired_min0, desired_extent0, desired_min1, desired_extent1, v};
Func consume;
// consumeというFuncへの外部
// Func::define_extern("関数名", 引数, 出力型, 出力次元)
consume.define_extern("consume", params, Int(32), 0);
consume.compute_root();
output() = consume();
```

外部関数`consume`の定義は以下のようになる.

[test/test-rt.h#L13-L31](https://github.com/fixstars/ion-kit/blob/master/test/test-rt.h#L13-L31)
```cpp
// 最後のoutが出力
// return 0はステータスコード的なもので処理の出力ではない
extern "C" 
int consume(halide_buffer_t *in, int desired_min0, int desired_extent0, int desired_min1, int desired_extent1, int32_t v, halide_buffer_t *out) {
    if (in->is_bounds_query()) {
        // Bounds query mode
        // 入力範囲の指定
        in->dim[0].min = desired_min0;
        in->dim[0].extent = desired_extent0;
        in->dim[1].min = desired_min1;
        in->dim[1].extent = desired_extent1;
    } else {
        // 実際の処理
        Halide::Runtime::Buffer<int32_t> ibuf(*in);
        for (int y=0; y<in->dim[1].extent; ++y) {
            for (int x=0; x<in->dim[0].extent; ++x) {
                std::cout << ibuf(x, y) + v << " ";
            }
            std::cout << std::endl;
        }
    }
    return 0;
}
```

HalideにはBounds Inferenceと呼ばれる（公式にそう言っているかは分からないが）, 出力の範囲と計算式から入力の参照範囲を計算する仕組みがある.

- [Halide tutorial lesson 8: Scheduling multi-stage pipelines
](https://halide-lang.org/tutorials/tutorial_lesson_08_scheduling_2.html)

```cpp
        // Note that consumer was evaluated over a 4x4 box, so Halide
        // automatically inferred that producer was needed over a 5x5
        // box. This is the same 'bounds inference' logic we saw in
        // the previous lesson, where it was used to detect and avoid
        // out-of-bounds reads from an input image.
```

この機構はHalideの枠組み内でのみ有効であるので, その外側である外部関数内では明示的に境界情報を指定する必要がある. 具体的には, 外部関数が境界を決定するモードで実行された場合（`is_bounds_query()`が真）は, その処理（この場合`consume`）が計算すべき範囲（`min`/`extent`）を指定する.

- Halideの公式リポジトリ内の例: [test/correctness/extern_stage.cpp](https://github.com/halide/Halide/blob/master/test/correctness/extern_stage.cpp)