`std::index_sequence<Seq...>`は基本的には複数のsize_t型の数字を一気に引数として指定するときに使う。以下が例。
複数の数字を引数に渡すだけなので、当然関数には`std::make_index_sequence`で指定した数字と同じ数の引数が必要。
```cpp
template <size_t ...Seq>
void PrintSequence(std::index_sequence<Seq...>)
{
    //ラムダ式: [](引数の型と名前){処理}(実際の引数);
    [](std::size_t a, std::size_t b, std::size_t c) { std::cout << a << ", " << b << ", " << c << std::endl; }(Seq...);
}

int main()
{
    // std::make_index_sequenceは指定した数だけ0からの連続したシーケンスを作成する。これだと0, 1, 2
    PrintSequence(std::make_index_sequence<3>());
}
```

ただ、以下のようにメンバー初期化リスト内で使うと、Seqの中身を1つずつ関数に渡す作業をSeqの数だけ繰り返すという処理に変わるらしい。

```cpp
class SomeClass {

public:
    std::array<char, 11> encrypted;

    void print() {
        std::cout << encrypted.data() << std::endl;
    }

    char Do(char c) {
        return c;
    }

    template<size_t ...Seq>
    //　Do(str[Seq])...のようにするとDoをSeqの数だけ繰り返し実行し、encryptedに追加するという挙動になる。
    SomeClass(const char* str, std::index_sequence<Seq...>) : encrypted{ Do(str[Seq])...} {
    }
};

int main()
{
    SomeClass sc("Konnichiwa", std::make_index_sequence<4>());
    sc.print(); // 出力結果: Konn
}
```