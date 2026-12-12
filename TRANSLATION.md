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

## Coverage

1,163 of 3,870 strings are translated so far:

| Module | Strings |
| --- | --- |
| Main menu, settings, updates | 149 |
| Controls, gamepad and help | 265 |
| Guided tutorial (outfield and goalkeeper) | 222 |
| Career and skills | 527 |

The remaining modules (competitions, match, data tables, online rooms, server
administration, commentary) are being added to the same branch.

## Checks

Every translated entry was compared with the source for:

- identical set of `{...}` placeholders;
- identical number of `|` separators (name|description);
- no leftover Portuguese or English words, except key names (Shift, Ctrl, Enter
  where the key itself is labelled in Latin on Chinese keyboards) and currency.

## Terminology

cierre 后卫, ala 边锋, pívot 前锋, saque de banda 界外球, entrada 上抢,
media 总评, volante 后腰, meia 前腰, ponta 边前卫, centroavante 中锋,
zagueiro 后卫, lateral 边后卫, guia da porteria 球门引导.

## License

Free to publish, edit and ship with the game. Credit to the volunteer
translators is enough.
