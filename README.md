Это форк репозитория Ильи Мутовкина - я пользуюсь этим скриптом каждый день и сжег токенов для удобства. Что поменялось, also TLDR:

Я рисую зрительские плоскости архитектурную всякую геометрию в разных слоях, и экспортирую отдельно. Все рисую сразу 3D полигонами, потому что хрен знает чем еще удобно рисовать это все в VW, как будто бы ничем. Скрипт есть только 3D полигоны, поэтому либо сразу рисуем ими, либо конвертируем командой Convert to 3D Polys. Скрипт спросит вас путь и название файла (прикручена проверка на кириллицу в пути, но следите за этим сами тоже пожалуйста, особенно на маке). Также спросит высоту зрительской плоскости, если выбран тип поверхностей Listening. Все проверил, у меня отлично работает. В ArrayCalc блок поверхностей будет называться так же, как вы назвали файл при экспорте, поэтому пишите что-то осмысленное. Будут у кого идеи, чем еще дополнить - пишите. Приятной работы.

## One dialog, the visible selection, and the final count

The script opens one custom dialog (`CreateLayout` / `RunLayoutDialog`), the same API on macOS and Windows:

- Plane type: Listening, Obstacle, or Structure
- Listening height, enabled only for Listening
- Name, used as the file name and as each plane's `Name` in the `.dbacv`
- Save folder, as a text field plus Browse (`GetFolder`)

Changing the type runs in the dialog handler. Obstacle and Structure disable the height field; Listening enables it again. Those planes have no listeners, so the file gets `ListenerHeight="0.01"`, the value ArrayCalc itself writes for a non-listening plane. The height you typed is still remembered, so switching back to Listening restores it.

Cancel closes the dialog. Nothing is written and no error dialog is shown. OK checks the path for non-ASCII characters, including Cyrillic, before writing. The warning stays in front of the export dialog, so another folder or another name can be chosen without starting over. Continue anyway keeps the path. Height, folder, and plane type are remembered with `GetSavedSetting` / `SetSavedSetting` (`VWArrayCalcExport`). The name is not remembered: a blank name still uses the object name when exactly one named 3D polygon is visible, otherwise `Plane_` plus the time.

ArrayCalc's Type column is the `PlaneType` attribute on every `RoomObject`:

| Dialog | PlaneType | Status |
| --- | --- | --- |
| Listening | 1 | Verified in ArrayCalc. An import showed Type "Listening", and a custom listener height is kept. |
| Obstacle | 2 | Verified in ArrayCalc. The Type column shows Obstacle, and the listener height is reset, which is expected because these planes have no listeners. |
| Structure | 4 | Verified in ArrayCalc. The Type column shows Structure, and the listener height is reset for the same reason. |

Code 3 is a real type whose name is still unknown, so it is not used.

The closing count uses the visible selection, criteria `((VSEL=TRUE))`. `SEL=TRUE` also returns objects that stay selected inside groups and symbols while the Object Info palette does not show them. That is why a run of 20 visible polygons could report hundreds of dropped planes. The summary is now:

- 3D polygons selected
- Exported (of those, the ones that produced at least one triangle)
- Skipped (visible 3D polygons that produced none), with a short reason, eight lines at most

A visible object that is not a 3D polygon is listed under "Not 3D polygons" and is not called a skipped plane. A selected group is not opened. A polygon that exported only some of its triangles counts as exported and is listed under Incomplete. `DEBUG_EXPORT = True` still appends the old counters.

Inside the `.dbacv`, each triangle is still its own plane (`RoomObject`, `Shape="6"`). Every plane in the file gets the chosen `PlaneType`. The name is `{chosen name}_{polygon number}_{triangle number}`. The project title stays `d&b ArrayCalc Exchange`. Geometry and colors are unchanged.

On macOS, `GetFolder` may return an HFS path (`Volume:Folder:`). The script converts that with `ConvertHSF2PosixPath` before writing. A path that already starts with `/` is left alone. A modern dialog text field only returns 255 characters, so Browse keeps the full path when the field shows only a prefix of it.
