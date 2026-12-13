# 幻想即興曲 — Fantaisie-Impromptu

![幻想即興曲](hero.jpg)

ショパン『幻想即興曲』（Op. 66）を、ロボットピアニストがグランドピアノで演奏する単一HTMLファイルのデモ。自動演奏を眺めるだけでなく、MIDI再生でクラシックの名曲10曲も聴けて、自由演奏モードでは自分でも弾ける。

**▶ デモ: https://nayuengin.github.io/chopin-fantaisie-impromptu/**

## 見どころ

- ハンマー、ダンパー、ペダルまで連動する3D自動演奏（全長4分31秒）
- MIDI再生の追加10曲は、全88鍵が見える「全鍵盤」視点で鍵とハンマーの動きを追える
- 手持ちの `.mid` ファイルを開く／ドロップすると、その曲も3Dピアノで再生される
- 自由演奏はマウス・PCキーに加えて、接続したMIDIキーボードでも弾ける（Web MIDI、Chrome / Edge）

## 遊び方

### 自動演奏

- 曲を選ぶ: 幻想即興曲（録音版）のほか、下の10曲をMIDIで再生できる
- スペース: 再生・一時停止／←→: 5秒移動／1〜8: 視点変更（8が全鍵盤）／P: ペダルの聴き比べ
- 幻想即興曲では区間セレクトで Allegro agitato、Largo、Moderato cantabile などへ移動

#### MIDI収録曲

| 曲 | 出典 |
| --- | --- |
| ベートーヴェン『エリーゼのために』 | Pianomi（CC0） |
| ベートーヴェン『月光』第1楽章 | Pianomi（CC0） |
| ドビュッシー『月の光』 | Pianomi（CC0） |
| ショパン ノクターン第2番 Op. 9-2 | Pianomi（CC0） |
| ショパン 前奏曲第15番『雨だれ』 | Pianomi（CC0） |
| リスト『愛の夢 第3番』 | Pianomi（CC0） |
| サティ『ジムノペディ第1番』 | Pianomi（CC0） |
| J.S.バッハ プレリュード第1番 BWV 846 | Mutopia Project（Public Domain） |
| モーツァルト『トルコ行進曲』 | Pianomi（CC0） |
| シューマン『トロイメライ』 | Pianomi（CC0） |

### 自由演奏

- 上部の「自由演奏」を選ぶと鍵盤が大きく映る。クリック・タップで演奏でき、ドラッグや和音も弾ける
- PCでは鍵盤に表示された英字キーがそのまま使える（白鍵 A S D F G H J K／黒鍵 W E T Y U）
- 「低い音へ」「高い音へ」（または矢印キー）で音域を移すと、全88鍵を演奏できる
- MIDIキーボードを接続する場合は「MIDIを接続」から許可する。ベロシティとサステインペダル（CC64）に対応
- スペースを押している間、または画面の「ダンパーペダル」でペダルが効く
- Escで自動演奏に戻る（再生位置は復元される）

## 技術メモ

- 単一HTMLファイル（約39MB）。外部リソースの読み込みはなく、フォントと音声とMIDIデータもすべて内蔵
- 描画は手書きの WebGL 2、音声は Web Audio。WebGL 2 対応ブラウザが必要（PC版 Chrome / Edge 推奨）
- 自由演奏とMIDI再生の音源は、内蔵の全曲録音から切り出したピアノ音を移調しているため、音域によって音色と余韻が変わる。MIDI再生とMIDIキーボード入力では打鍵の強さが音量に反映される

## クレジット

- 幻想即興曲の楽譜: Mutopia 由来（Noctave, after Mutopia — G. D. Lederfein / H. Scholtz）
- 追加曲のMIDIデータ: 上表の各出典（Pianomi は CC0 1.0、Mutopia Project は Public Domain で配布されているものを使用）
- 音源: VCSL Grand Piano, Steinway B — Versilian Studios
