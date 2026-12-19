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

Keys and entry order follow `modelo.pot` (3,903 entries). `en.po`, `es.po` and
`tr.po` are the full structural references. `pt.po` is a 407-entry partial pack,
so it was not used as the entry-count baseline.

## Coverage

All 3,903 strings are translated, every module of `modelo.pot`:

| Module | Strings |
| --- | --- |
| Main menu, settings, updates | 150 |
| Interface, controls and help, sound glossary | 332 |
| Career, competitions and tutorial core | 586 |
| Career, cup, result and tutorial screens | 704 |
| Match, referee calls, replays | 403 |
| Data tables (tactics, positions, countries) | 184 |
| Online lobby, ranked play and chat | 1,084 |
| Server rooms and administration | 407 |
| Commentary categories | 23 |
| Scene descriptions | 30 |

The pack also follows the current template structure: 77 entries use
`msgid_plural` with one Chinese `msgstr[0]` (`nplurals=1`), and the seven
league-table headers carry `msgctxt "tabela"`.

The 1.1.1 template added 50 entries, all translated here: ranked queue (join,
waiting, leaving, queue list), format size options and formation choice, and the
leave-tutorial prompt.

The 1.1.2 template added 17 entries and removed 2, and the file is rebuilt on
that template: room notices ("Avisos da sala"), the ranked split between current
season and all seasons, the new disconnect messages, "Na sala, {mensagem}",
"Na trave" calls and the half-time full-time calls.

Since 1.1.2 the template added 11 entries and removed 5; the file is rebuilt on
the 1.1.4 template: the physical condition percentage, the leave-room,
leave-match and cancel-match confirmations, the match-goals checklist in the
pause and half-time menu ("Metas desta partida"), and the revised
dangerous-free-kick tips.

## Data files

Strings stored in `data/*.txt` are never translated at runtime. Match goals and
contract clauses (`data/metas.txt`) keep their Portuguese text even when the
interface around them is Chinese — and they stay Portuguese in Spanish and
Turkish as well, so this is not a missing entry. The `.po` already carries all
34 of those texts, so once the data layer passes them through `tr()` the Chinese
appears with no further work.

A few strings built in code are not in the template at all and also stay in
Portuguese in every language: the preset name `Coringa`, the condition word
`descansado`, the fame word `desconhecido` and the `Language. Idioma.` title.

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
every build; the current build reports 0 problems across 3,903 entries.

## Terminology

cierre 后卫, ala 边锋, pívot 前锋, saque de banda 界外球, entrada 上抢,
media 总评, volante 后腰, meia 前腰, ponta 边前卫, centroavante 中锋,
zagueiro 中后卫, lateral 边后卫, guia da porteria 球门引导,
mata-mata 淘汰赛, pontos corridos 循环积分赛, tiro de meta 球门球,
pênaltis 点球, escanteio 角球, falta 任意球, drible 过人,
desarme 抢断, carrinho 铲球, fôlego 体力, ranqueada 排位赛,
turno único 单循环, turno e returno 双循环, ficha 方案.

Keys are spoken by their labels: J 射门, F 传球, K 抢断, X 传中, U/I 选择队友.

## License

Free to publish, edit and ship with the game. Credit to the volunteer
translators is enough.
