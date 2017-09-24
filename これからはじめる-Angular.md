# これからはじめる Angular
* https://twitter.com/laco2net

## スライド
* http://slides.com/laco/html5conf-2017#/

## メモ
* Angular Overview(なぜ人気なのか)
    * Angular
        * Web 標準と親和性がある
        * シンプル
        * 簡単
        * パフォーマンスが高い
        * フルスタック
        * TypeScript
    * Web 標準
        * ECMAScript 2015 +
            * class やアローファンクション
        * ES Modules
            * Import, export
        * Web Animations API
        * Wb Components
            * カスタムエレメンツ、シャドー DOM
        * ES Proposal
            * Decorators, Observables, Zone
    * シンプル
        * コンポーネント定義
        * テンプレートシンタックス
        * Angular CLI
            * エコシステムも簡単
            * Angular チームの考えている最善のフローで成り立っている
    * パフォーマンス
        * 変更検知が早い
            * 仮想 DOM は使っていない
                * 仮想 DOM は DOM の変更回数を減らす
                * Angular は DOM の変更処理を早くする
    * フルスタック
        * @angular/core, common, forms, http, router, material, platform-server, service-worker, language-service…
            * service-worker : PWA
            * language-service : エディタ
    * TypeScript
        * ECMAScript のスーパーセット
        * Angular で使う上では型ベースの DI ができる
        * Static Types
            * Compiler check
        * @Decorators()
            * JS の構文 Stage 2(もうちょっと)
        * Type-based DI
        * Language Service
            * エディタ補完機能
            * 定義元ジャンプの機能とかもできる
* Basic APIs
    * @Component()
        * コンポーネントを作るための API
        * selector, template, styles が定義できる
        * データバインディングも
    * @Input() / @Output()
        * Component Tree
            * トップダウンデータフロー (@Input())
            * ボトムアップイベントシステム (@Output())
                * コンポーネント独自のイベントを拾うために使う
    * @Directive()
        * DOM 要素の拡張
    * @Pipe()
        * View レベルのデータの変換
            * 数値の 3 桁区切りのカンマとか
    * @NgModule()
        * Angular Architecture
            * Application > Platform > Module
        * Angular Modules
            * Angular の Component や Pipe などをまとめたもの → ライブラリ提供時などに使用
        * Angular Platform
            * Angular を様々な環境で動かすための機能を提供
                * browser, browser-dynamic, service
* Angular is Platform
    * フレームワークからプラットフォームへ
    * 何が Angular の仕事なのか？
    * 責任
        * Render View
            * データを View に変換する
            * DOM をレンダリングする
        * モデルの変更を検知する
            * モデルの何処かで変更が発生したときに DOM を変更する
        * View の切り替え
            * ルーティング
            * SPA が基本なので高品質なルーティングライブラリが公式にある
            * パスとコンポーネントがマップされている
            * Guard & Resolve
            * Lazy-Loading できる
                * 実行時に読み込むことができる
                * 最初の View に必要なサイズが小さい
        * Ajax
            * Http Service が提供されている
            * Observable ベースである (RxJS)
                * 遅延実行可能
                * Aborting できる
                    * Promise でできないことができる
                * Multi-Responses
            * Interceptor
                * アプリケーションがリクエストを投げたりレスポンスを受け取るときの割り込みが可能
        * SSR
            * 元になる HTML を渡して
        * Angular Material
            * Material Design のデザインが公式で提供されている
* Augury
    * Chrome 拡張
* Doc
    * Angular.io
    * angular.io も Angular のアプリケーションとして提供されている
* Angular の学び方
    * Angular.io を読む
    * Angular CLI を知る
    * Web の標準を知る
        * ES2015+
        * ES Modules
        * TypeScript
* Semantic Version
    * 半年に一回メジャーバージョンアップ
    * Angular
