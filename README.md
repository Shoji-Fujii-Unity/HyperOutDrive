# HyperOutDrive
### ハイパーアウトドライブ — リアルな景色を駆け抜ける3Dレーシング

この README は対応言語（日本語 / English / Español）でゲーム内容を説明しています。
ゲーム内の表示言語は 日本語・English・Español・Français・Deutsch の5言語から切り替えできます。

---

## 日本語

### 起動方法
1. このフォルダ内の `index.html` をブラウザで開きます（ダブルクリックでOK、インストール不要）。
2. タイトル画面で **ゲームスタート** を押します。
3. ステージ一覧からステージを選んで走ります。

※ ライブラリ（three.js など）を CDN から読み込むため、**初回の起動だけインターネット接続が必要**です。
※ WebGL 非対応の環境では動作しません。画面が真っ暗な場合はブラウザのハードウェアアクセラレーションを有効にしてください。

### 旧作からの主な進化
| 項目 | Neon Drive Odyssey | HyperOutDrive |
| --- | --- | --- |
| 走行物理 | 疑似的な速度制御 | 120Hz固定ステップの横スリップ物理（グリップ限界・ドリフト・惯性ドリフト） |
| 速度感 | 一定 | 最高 約230km/h（NOS使用時 約290km/h）、速度で変わるステア／グリップ |
| コース | 自動生成 | 海岸道路／渓谷／アルペン／森林トンネル／山岳の5テーマ。アスファルト、路面標示、コンクリート壁と自然な夕景 |
| 演出 | 簡易 | 控えめな反射・フォグ・パーティクル・手続き型サウンド＆BGM |
| 対人要素 | なし | リバル4台との順位争い、追い越し／ニアミス／ドラフト加点、**ゴースト（自己最速データ）再生** |
| モード | 1種類 | ノーマル／タイムアタック／ZEN（練習）の3モード |
| 記録 | ベスト1件 | 各ステージ**トップ5**＋メダル（金銀銅）＋スター（最大90） |
| 入力 | キーボード／タッチ | ＋ゲームパッド、ジャイロ（傾き操作）、アナログステア |
| 言語 | 3言語 | 5言語 |

### 操作方法
**キーボード**
- `W` 加速 ／ `S` 減速・バック ／ `A` `D` ハンドル
- `Space` ドリフト（ハンドブレーキ） ／ `Shift` NOS（ブースト）
- `R` コースアウトからの復帰
- `Esc` 一時停止 ／ `F` 全画面

**ゲームパッド**
- 左スティック＝ハンドル ／ `RT`＝加速 ／ `LT`＝減速
- `A`＝NOS ／ `B`＝ドリフト ／ `Start`＝一時停止・再開
- ブラウザのゲームパッド機能に対応したコントローラーを接続し、ゲーム画面でボタンを押すと認識されます。スティック中央の小さな入力は無視されます。

**スマートフォン／タッチ**
- 横画面でプレイ（左下半分＝ハンドル、右下＝GAS / BRK / DRIFT / NOS）
- 設定の「傾き操作」を ON にすると本体の傾きでステアできます

### 走行のしくみ
- **NOS ゲージ**：オーブ収集・ドリフト・NOSパッド・ジャンプで溜まります。`Shift` で解放すると最高速度と加速が上昇します。
- **コンボ**：アクションを連続で成功させると倍率が上昇。**壁にぶつけるとリセット**されます。
- **LIFE（ダメージ）**：壁への激突・縁石外（OFF ROAD）・リバル接触で減少。ゲージが0になるとゲームオーバーです。**チェックポイントを通過すると少し修復**されます。
- **得点**：オーブ／ドリフト／ニアミス／追い越し／ジャンプ／NOSパッド／チェックポイントの合算（コンボ倍率適用）。ゴール時間でメダルが決まります。
- **タイムアタック**：制限時間内で走り、チェックポイントごとに延長。ゼロで失格。
- **ZEN**：ダメージ・時間制限なしの練習走行（記録とゴーストは残りません）。
- **ゴースト**：そのステージの自己最速走行が半透明のマシンとして走ります。設定の「ゴースト」でON/OFF。

### 設定できるもの
描画品質（自動／高／中／低 ※低はブロム OFF）、音量・音楽音量、画面シェイク、傾き操作、ゴースト表示、エフェクト、カメラ（追従／車載／遠景）、言語、データ削除。

### 記録の保存
- 記録（解放ステージ・ベスト5・メダル・ゴースト・設定）はブラウザの **localStorage**（キー名 `hyperoutdrive_v1`）に保存されます。旧タイトルのデータとは分離し、旧キー `hyperneon_overdrive_v1` のデータは変更・削除しません。サーバーへの送信はありません。
- 削除するには 設定 → **データ削除**。ブラウザのサイトデータ消去でも削除されます。
- ゴーストデータが容量上限を超えた場合は自動で古いゴーストから削除されます。

### つまずいたら
- 動かない／音が鳴らない → 初回はネット接続を確認し、ページを再読み込み（音が鳴らない場合は画面を一度タップ／クリック）。
- 重い → 設定の描画品質を「中」または「低」にします。
- 操作できない → `R` で復帰、または `Esc` → 再開。タッチ端末は横画面にします。

### 技術メモ（制作向け）
- 単一ファイル構成（HTML + CSS + JavaScript）。ビルド不要。
- three.js **r128（UMD）** と同バージョンの `examples/js` ポストプロセス（EffectComposer / RenderPass / ShaderPass / UnrealBloomPass）を jsDelivr CDN から読み込みます。ES Modules / importmap は使いません。
- ブルームの読み込みに失敗した場合は通常のレンダリングへ自動でフォールバックします。
- コースはステージ番号から再現可能なシード値で自動生成されます（距離・幅・カーブ・チェックポイント数はステージ進行に伴い変化）。

---

## English

**HyperOutDrive** is a realistic-styled 3D highway racer built with Three.js, evolving the original *Neon Drive Odyssey*.

**Run it:** open `index.html` in a modern browser. Libraries are loaded from a CDN, so the first launch needs an internet connection. WebGL is required.

**What's new**
- 120 Hz fixed-step physics with a real lateral-slip model: grip limit, drift, hang-off, speed-sensitive steering.
- Up to ~230 km/h (about 290 km/h with NOS) across five grounded settings: coastal highway, canyon pass, alpine night, forest tunnel and mountain dawn.
- Procedural asphalt, subtle tire wear, painted road edges, concrete barriers, natural sky and restrained vehicle lighting.
- Rival traffic with ranks, overtaking and near-miss bonuses, plus a **ghost** of your best run.
- Post-processing bloom, screen shake, speed lines, particles, procedural synth SFX and music.
- Three modes: Normal, Time Attack (checkpoints extend the clock), ZEN (practice, no records).
- Top-5 leaderboard per stage, gold/silver/bronze medals, up to 90 stars.
- Keyboard, gamepad, tilt (gyroscope) and analog touch steering. Five UI languages.

**Controls** — Keyboard: `W`/`S` accelerate/brake, `A`/`D` steer, `Space` handbrake, `Shift` NOS, `R` recover to track, `Esc` pause, `F` fullscreen.
Gamepad: left stick steer, `RT` gas, `LT` brake, `A` NOS, `B` drift, `Start` pause/resume. Connect a browser-compatible controller and press a button in the game to activate it; small stick drift around the center is filtered.
Touch: landscape; left half steers, right half has GAS / BRK / DRIFT / NOS.

**Rules** — Fill the NOS gauge with orbs, drifts, jumps and boost pads. Chain actions to raise the combo multiplier (crashing resets it). Damage builds up from wall impacts, off-road driving and rival contact; clearing a checkpoint repairs a little. Zero damage ends the run.

**Data** — progress, top-5 times, medals, ghosts and settings are stored in `localStorage` under the title-specific key `hyperoutdrive_v1`. Data under the former key `hyperneon_overdrive_v1` is left untouched. Use **Settings → Reset data** to erase HyperOutDrive data.
If browser storage runs out, older ghost recordings are removed first; newer recordings and other progress are kept whenever possible.

**Performance** — lower the graphics quality (Medium/Low disables bloom) if the frame rate drops.

---

## Español

**HyperOutDrive** es un juego de carreras 3D de estilo realista para navegador, creado con Three.js y evolución de *Neon Drive Odyssey*.

**Cómo iniciar:** abre `index.html` en un navegador moderno. Las librerías se cargan desde un CDN, así que el primer arranque necesita internet. Requiere WebGL.

**Novedades**
- Física con paso fijo de 120 Hz y modelo real de deslizamiento lateral: límite de agarre, derrape, inercia y dirección sensible a la velocidad.
- Hasta ~230 km/h (unos 290 km/h con NOS) y cinco mundos temáticos con firme peraltado.
- Tráfico rival con clasificación, adelantamientos y bonus por proximidad, más **fantasma** de tu mejor vuelta.
- Bloom, vibración de pantalla, líneas de velocidad, partículas y sonido sintetizado procedural.
- Tres modos: Normal, Contra el reloj (los puntos de control amplían el tiempo) y ZEN (práctica, sin récords).
- Top 5 por etapa, medallas oro/plata/bronce y hasta 90 estrellas.
- Teclado, mando, giroscopio y dirección táctil analógica. Cinco idiomas.

**Controles** — Teclado: `W`/`S` acelerar/frenar, `A`/`D` girar, `Espacio` freno de mano, `Shift` NOS, `R` volver a la pista, `Esc` pausa, `F` pantalla completa.
Mando: stick izquierdo gira, `RT` acelera, `LT` frena, `A` NOS, `B` derrape, `Start` pausa.
Táctil: apaisado; mitad izquierda dirige, mitad derecha GAS / FRENO / DERRAPE / NOS.

**Reglas** — Carga el NOS con orbes, derrapes, saltos y tapones de impulso. Encadena acciones para subir el multiplicador (chocar lo reinicia). El daño aumenta por impactos, salirse del asfalto y contacto con rivales; cada punto de control repara un poco. Con daño máximo termina la partida.

**Datos** — el progreso, los mejores tiempos, medallas, fantasmas y ajustes se guardan en `localStorage` (clave exclusiva `hyperoutdrive_v1`). Los datos de la clave anterior `hyperneon_overdrive_v1` no se modifican. Usa **Ajustes → Borrar datos** para reiniciar los datos de HyperOutDrive.
Si se agota el almacenamiento del navegador, se eliminan primero los fantasmas más antiguos; se conservan los más recientes y el progreso siempre que sea posible.

**Rendimiento** — baja la calidad gráfica (Baja desactiva el bloom) si bajan los FPS.
