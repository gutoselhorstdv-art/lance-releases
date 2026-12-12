# Simplified Chinese localization for Lance

File: `idiomas/zh_CN.po`

Lance already loads any `.po` placed in `idiomas/` next to the executable
(`scripts/core/i18n.gd`), so no code change is needed.

## Install

1. Close Lance.
2. Copy `idiomas/zh_CN.po` into the game's `idiomas` folder.
3. Open the game, go to Settings → Language and pick **简体中文**.

## Chinese title

The game is titled **兰西** (Lánxī) in Chinese, a transliteration of the
Brazilian Portuguese pronunciation of "Lance" ([ˈlɐ̃.si]). The English spelling
"Lance" is not kept in the Chinese text, and the same two characters are used in
every string where the game refers to itself.

## Reference

Keys and entry order follow `modelo.pot` (3,870 entries). `en.po`, `es.po` and
`tr.po` are the full structural references. `pt.po` is a 421-entry partial pack,
so it was not used as the entry-count baseline.

## Coverage

All 3,870 strings are translated, every module of `modelo.pot`:

| Module | Strings |
| --- | --- |
| Main menu, settings, updates | 149 |
| Controls, gamepad and help | 265 |
| Guided tutorial (outfield and goalkeeper) | 222 |
| Career and skills | 527 |
| Competitions, cups, league tables | 374 |
| Match, referee calls, replays | 470 |
| Data tables (tactics, positions, countries) | 184 |
| Settings, accessibility, sound glossary | 163 |
| Online rooms, accounts, ranking, chat | 1,068 |
| Server administration, feedback triage | 403 |
| Commentary categories | 23 |
| Misc messages | 22 |

The pack also follows the current template structure: 77 entries use
`msgid_plural` with one Chinese `msgstr[0]` (`nplurals=1`), and the seven
league-table headers carry `msgctxt "tabela"`.

## Checks

Every entry was compared with the source for:

- identical set of `{...}` placeholders, in both the singular and plural source
  forms of plural entries;
- identical number of `|` separators (name|description);
- identical `\n` line breaks and blank lines;
- Chinese punctuation at fragment boundaries where the source splits a sentence
  with spaces;
- no leftover Portuguese or English words, except key names (Shift, Ctrl, Enter,
  Page Up, F5, F6 — the labels printed on Chinese keyboards), file names
  (`data/torneio_notas.txt`, `--admins`) and brand names (Windows, Steam Audio,
  HRTF, Karkarah Studios, Radmin, VPN, Markdown, VS Code).

`msgfmt -c` exits 0. A script re-checks placeholders, bars and line breaks on
every build; the current build reports 0 problems across 3,870 entries.

## Terminology

cierre 后卫, ala 边锋, pívot 前锋, saque de banda 界外球, entrada 上抢,
media 总评, volante 后腰, meia 前腰, ponta 边前卫, centroavante 中锋,
zagueiro 中后卫, lateral 边后卫, guia da porteria 球门引导,
mata-mata 淘汰赛, pontos corridos 循环积分赛, tiro de meta 球门球,
pênaltis 点球, escanteio 角球, falta 任意球, drible 过人,
desarme 抢断, carrinho 铲球, fôlego 体力.

Keys are spoken by their labels: J 射门, F 传球, K 抢断, X 传中, U/I 选择队友.

## License

Free to publish, edit and ship with the game. Credit to the volunteer
translators is enough.
