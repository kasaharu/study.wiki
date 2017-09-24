# Deep dive into TypeScript
* https://twitter.com/brn227

## スライド
* https://speakerdeck.com/brn/deep-dive-into-typescript

## メモ
* TypeScript とは
    * EcmaScript proposal の機能を先取りした AltJS の一種
    * 型がある
* 型が必要
    * コンパイルできる → Runtime エラーは起きる
    * 最低限の検証が静的にできる
    * 大規模開発だと手助けになる
* DefinitelyTyped
    * 3rd Party 製の型定義を管理している GitHub repo
    * 型付けはボランティア
    * 自作のライブラリは自分で定義する
* Bable…?
    * Babel も TypeScript がコンパイルできる
    * → が、型チェックない
* Flowtype…?
    * Microsoft のバックアップがでかい
* 型システム
    * 構造的部分型
    * オブジェクトの構造に注目した
    * 型の整合性は型の構造のみ → 構造が型を規定する
    * JS は即時オブジェクトが多い
* Namespaces
    * 方と変数名は違うネームスペースに属している
* 型推論もついている
* Generics
    * 総称型
* 型の生成
    * Type Alias, Insersection Type, Union Type
    * String Literal Types, Index Type
* 型を絞り込む
* never 型
    * 到達不能 → 何もできない
    * Enum のキーチェック忘れを防げる
* Mapped Type
* Variance
    * 相互代入可能
        * 共変、反変、双変
    * Generics は
* チューリング完全
* Language Service
    * 何か？
        * IDE サポート用のサービス
    * 現状
        * Angular
    * AST
* 次回リリース
    * Next 2017/10
        * オートコンプリートで import の補完
        * nolmplicitAny のエラーを QuickFix で片付けをする
        * Unique-Symbol 型を computed-…
        * Incremental compliler API の提供
            * Watch モードの速度改善
        * @ts-ignore コメントで JS もエラーを抑制可能に
* 今後の実装ロードマップ
    * Plans
        * 複数の tsconfig.json のサポート
        * 可変長型のサポート
        * Non Structural Subtyping のサポート
        * 型ファイルの宣言の集約とエラーレポーティングの改善
        * 新しい ES Decorator の実装
            * TS 2.5 時点では少し古い
        * Design Time Decorator
            * コンパイル時 Ambient 宣言内で…
        * Dynamic import を含めた import 宣言以外の方法での型推論
        * 型定義ファイルがなかった場合に @types の QuickFix を定時