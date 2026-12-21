# canonical/ — 正本置き場

ここが「正本」。Space や画面はここの写し（表示）であり、正本ではない。

## ルール（案）

- 正本の更新は、管理者の OK が出た改善レポートに基づいてのみ行う。
- 各人の Muse は定期的にここを拾い上げ、自分の Space へそのまま反映する。
  読み替え・作り直しはしない（再現度を落とすため）。
- 監視役が正本と写しの差分を機械チェックし、結果を `reports/` に残す。
- 実個人データは置かない。サンプルデータのみ。

## 置くもの（予定）

- 食事レポートの型（表示仕様・判定ルール）
- トレーニングメニューの型
- 日記・健康・在庫など各ドメインの型

## エージェント定義（agents/）

- [司令塔シロ](agents/commander-shiro.md) / [検証いぬ](agents/dog-verifier.md) / [食事うさぎ](agents/rabbit-meals.md) / [健康ひつじ](agents/sheep-health.md) / [日記とり](agents/bird-diary.md) / [筋肉とら](agents/tiger-training.md) / [資産ねずみ](agents/mouse-assets.md) / [環境へび](agents/snake-environment.md) / [調査さる](agents/monkey-research.md)
- [客員検証（外部モデル枠）](agents/guest-verifier.md) — 常駐ではなく検証いぬの外部相棒。最初の外部モデルはGemini（無料枠）。送るのは伏せ字・要約のみ、APIキーと個人情報は正本に置かない。
- [共通テンプレート](agent-template.md) / [記憶屋ロジック](memory-keeper-logic.md)
