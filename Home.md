Tipsをここに記載する。

## Combineについて
- [(at)PublishedがどのようにSwiftUIのViewを更新するのか](https://qiita.com/yimajo/items/8846207d2b7a17ace809)
- [動作原理から理解するSwiftUI](https://qiita.com/yusuga/items/5ad13bf54952e1daca2e)
- [SwiftUI Property WrappersクラスのwrappedValue・projectedValue一覧表](https://qiita.com/crea/items/0b59722ab21e8c6cbb30)
- [SwiftUIとCombineを使ったMVVMの実装](https://tech.toreta.in/entry/2019/12/24/104612)
- [Observing Core Data Changes with a Custom Combine Publisher](https://www.mattmoriarity.com/observing-core-data-changes-with-combine/custom-publisher/)
- [Using Combine](https://heckj.github.io/swiftui-notes/)
## SwiftUIについて
### TextField
数字をBindするのに、TextFieldの`value`タイプを使えばいけるかと思ったが、うまく機能しなかった。(Xcode11.6)
そこで以下の記事にあるように、`Int`を`String`に変換しつつBindを維持する手法を選んだ。
- [Xcode 11.5 SwiftUI【TextField 数値Bindingしたい】](https://ameblo.jp/mojeld/entry-12602066438.html)

## Xcode12について
- [SwiftUIを楽にするSwift 5.3の新機能](https://zenn.dev/koher/articles/swift53-for-swiftui)