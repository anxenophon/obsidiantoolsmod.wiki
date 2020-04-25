# mcmod.info
src\main\resourcesフォルダに入っているこのファイルの内容が、<br>
Minecraft内のMOD情報として表示される。<br>

* 記入例<br>
[<br>
{<br>
  "modid": "obsidiantoolsmod",<br>
  "name": "Obsidian Tools Mod",<br>
  "description": "黒曜石を使ったなんかです。",<br>
  "version": "1.0.0",<br>
  "mcversion": "1.12.2",<br>
  "url": "https://github.com/anxenophon/obsidiantoolsmod",<br>
  "authorList": ["xenophon_aoc"],<br>
  "credits": "",<br>
  "logoFile": "assets/obsidiantoolsmod/logo.png",<br>
  "dependencies": ["mod_MinecraftForge"]<br>
}<br>
]<br>
<br>

* 解説<br>
  modid：MODのID。<br>
  name：MODの名前。<br>
  description：MODの説明。一応日本語も使える。<br>
  version：MODのバージョン。<br>
  mcversion：対象のMinecraftのバージョン。<br>
  url：MODの公開されているサイトのURL<br>
  updateUrl：アップデート用URL……らしい。<br>
  authorList：作者リスト。<br>
  credits：クレジット。作者リスト以外に書いときたい人がいれば。<br>
  logoFile：ロゴファイルの格納場所。<br>
  screenshots：スクリーンショット……らしい。<br>
　requiredMods：前提MODのmodid。<br>
  dependencies：先に読み込んでほしいMODのmodid。<br>
　dependants：後に読み込んでほしいMODのmodid。<br>