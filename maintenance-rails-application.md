現場Rails第10章を引用して、まとめ

### small version up
- bundle update
- bundle update の自動化
    - dependabot

### large version up
- リリースのチェックポイントを設ける

## アプリケーションの複雑性
ケースバイケースなのでなんとも言えないところだが・・
自分の解釈も含めて書く

### コードをどこに記述するか
- [x] 画面の入力値とモデルの整合性が取れない場合
- [x] オブジェクトが保持する値をControllerで書き換えてしまっている場合
- [ ] Viewにビジネスロジックが混入してしまっている場合
- [ ] モデル固有の表示ロジックの分離
    - Decoratorパターン
    - https://qiita.com/shizuma/items/ce9e863e9c94e88e0a57

### 共通化
- model, controller, view それぞれの共通化方法を説明
- mix-in
    - ActiveSupport::Concern
- sti
    - 共通機能を基底クラスに

### 新しい構造を追加
