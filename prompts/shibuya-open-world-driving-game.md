# Shibuya Open-World Driving Game

By [すぐる \| ChatGPTガチ勢 𝕏](https://x.com/SuguruKun_ai) · [View on X](https://x.com/SuguruKun_ai/status/2131953259095204072) · [Play](https://sites.uravation.com/shibuya-afterglow/) · posted Dec 13, 2026

**[Watch the video and copy the prompt on agentplugins.pro →](https://agentplugins.pro/ai-games/gpt-6-3-astra/shibuya-open-world-driving-game/?utm_source=github&utm_medium=readme&utm_campaign=awesome-gpt-6.3-astra-games)**

## Prompt

Copied word for word from [where the creator shared it](https://x.com/SuguruKun_ai/status/2131953276686049459). It belongs to すぐる \| ChatGPTガチ勢 𝕏.

```text
渋谷を舞台にしたオープンワールドのブラウザゲームを、完成品の水準まで作ってください。

【遊び】
渋谷駅前から始まり、歩く・車に乗る・街を走り回る・ぶつける・降りて別の車に乗る、を繰り返せる街にする。
道玄坂・センター街・公園通り・宮下公園・明治通り・スクランブル交差点の位置関係は実際の渋谷に寄せる（OpenStreetMap などの地図データを使ってよい）。
ミッションは短い追跡が1つあればよい。街を走り回ること自体が楽しいことを最優先にする。

【見た目】
雨上がりの夜。濡れた路面の反射、ネオン、歩行者と車の流れ。
建物・車・人は Blender を Python で動かして3Dモデルとして作る。画像生成の絵を板に貼って建物に見せる作り方はしない（看板の絵柄だけは可）。
実在の店名・企業ロゴ・既存ゲームのロゴや画面の見た目は使わない。

【進め方】
- 最初に PLAN.md（目的・基本の流れ・操作・勝ち負け・見た目の方針・作る順番）を書き、それに沿って作る。three.js は最新版を使う。
- これは無人で進める作業です。「動いた」で止めない。Playwright で実際に遊び、スクショを撮り、厳しいレビュアーとして批評し、直す、を繰り返す。試作ではなく完成したゲームに見えるまで続ける。
- 自動で運転してスクショを撮る仕組み、fps を測る仕組みを作ることも仕事に含む。合格の基準は自分で決めて .logs/ に記録する。
- If your chosen approach creates an obstacle causing you to stop or pause work, change your approach within the task scope and continue unless the user's instructions, an applicable policy, or a genuine technical dependency independently requires that condition.
- 一部ができない時は残りを仕上げ、できなかった物と理由を最後に書く。
- 6時間かけて、できる限り良い物にしてください。
```

[All games in this collection](../README.md)
