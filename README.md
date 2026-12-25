# Claude Opus 5.6 モデリングフロー

Claude Opus 5.6 に直接 Blender を python で叩かせてモデリング->レンダリング確認ループさせる <br/>
Tripo, Meshy 不要

モデリングセッションでは、 Opus 5.6 の思考エフォートを `high` にすることを推奨

## 必要なもの
- Blender
- Claude Pro プラン (Opus 5.6)
- Claude Code などエージェントハーネス
- Google アカウント
- ChatGPT アカウント (Free プラン)

あれば便利
- gflow-cli (Claude に Nanobanana を叩かせる)

Googleの自動化方針に反する可能性があるので、<br/>
怖い人は BAN されても困らない垢を使うか、正規手段を取ること推奨

## 重要方針

- プロンプトより参照画像を厚く！
  - (Opus 5.6 は見た目を近づける能力が高い)
- やり方は指示しない。Opus 5.6 に任せる。
- 長時間タスクを投げて放置
- 確かめ方は渡す: 参考画像と同じ構図でレンダさせて、重ねて比較させる

## 必要な参照画像

コンセプト画像は GPT Image<br/>
画像編集は Nanobanana が得意かも

Google アカウントで Google Flow にログインし、
Nanobanana 3 は 1K で 20枚/日、 Nanobanana 2.1 と 2 Lite は合算で 400枚/日
無料枠で生成できるはず。(2026年12月時点)


- コンセプト画 (画風・雰囲気の基準)
- 正面 A ポーズ
- 全身の四面図 (正面・左側面・背面・右側面)
- 髪を除いた衣装図 (正面・背面)
- 服の前を閉じた状態の衣装図 (着こなしを変える場合)
- 顔アップ (正面・斜め45°・真横)
- 髪なしの頭 (正面・斜め45°・真横)
- 髪の構造図 (正面・側面・背面・頭頂、束ごとに色分け)
- 表情シート (まばたき、笑顔、あ・い・う・え・お)
- 手 (甲・掌・横・脱力・グー・ピース)
- 小物 (ヘッドセット、チョーカー、ベルトなど)
- 靴 (正面・側面・背面・靴底)

## 参考ポスト

- https://x.com/zaramentic
- https://x.com/harddeluxe/status/2135181755590357290
- https://x.com/towa_aidev/status/2135290848241983730
- https://x.com/slot_asuna_ai/status/2134941478279692309
- https://x.com/gamemangaanime/status/2135703201211146331
- https://x.com/ineongo/status/2135615055479914738
- https://x.com/Rakhsh_/status/2135215681432125774

## What's First?

これ見せてAIに聞け。
