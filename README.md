«Мне за эту разработку такую премию дадут» (с) инженер Лапенко

Ниже код для первого теста выхода в свет плагина для экспорта Listening Planes напрямую из VW. 
Версии, на которых проходили успешные тесты: VW 2026 Update 3 Win, VW 2025 Update 8 Mac. 

Ввиду моей лени, слабого чувства юмора и полного непонимания происходящего внутри кода, есть ряд особенностей по установке и использованию, которые я постарался изложить ниже в единой куче:

1) Установка осуществляется путем вставки кода по следующему пути Tools -> Pluguins -> Pluguin Manager, вкладка Custom Pluguins ->Command, далее Edit Script, Language -> Python Script. Вставляем код и жмякаем оки.
   Папку экспорта больше не нужно создавать руками и не нужно прописывать в коде. Один диалог спрашивает Listening height, имя и папку. У папки есть поле и кнопка Browse (штатный GetFolder, и на Windows, и на macOS). Высота и папка запоминаются до следующего запуска. Отмена закрывает диалог: файла нет и окна с ошибкой нет.
   Если в папке или в имени файла есть кириллица или любые другие символы не из ASCII, по OK, до записи файла, появляется предупреждение: ArrayCalc, особенно на macOS, может не открыть такой файл. Можно поправить путь в том же диалоге или продолжить всё равно.
   В том же диалоге выбирается тип плоскости: Listening, Obstacle или Structure. Для Listening высота слушателя активна и пишется в файл. Для Obstacle и Structure поле высоты гаснет: у этих плоскостей слушателей нет, и в файл пишется 0.01, как это делает сам ArrayCalc. Тип запоминается вместе с высотой и папкой. Listening — это PlaneType 1, это проверено импортом. Obstacle (2) и Structure (4) — лучшее известное соответствие по реальному файлу ArrayCalc, но эти два числа не подтверждены подписью в интерфейсе ArrayCalc.
  Далее понадобится вытащить кнопку вызова скрипта в удобное место. Предлагаю: Tools -> Workspace -> Edit current Workspace. Слева в Commands можно вбить твое имя плагина. Справа раскрываем список, например Tools и переносим плагин в удобное место в списке. Как ты теперь догадался, после сохранения быстрый вызов срипта доступен прямо в выпадающем списке Tools. 

3) Особенности экспортируемых объектов. Данная версия рассчитана на работу с 3D Polygon объектами ТОЛЬКО. Взял я это из своего опыта работы с вектором в подготовительном процессе для ArrayCalc. Обычно я брал 3d poly и обрисовывал нужные мне плоскости в ихначальной модели на новом слое/классе. Далее выгонял эти объекты в скетчап, ну и дальше сам знаешь. 
  Теперь достаточно проследить, чтобы все объекты либо изначально были 3d Polygon (окно Object Info справа поможет тебе определить тип объекита), либо требуется их конвертация. Этот процесс доступен по вызову команды Convert to 3d Poly(после нажатия кнопки F, то есть респект - после "ungroup"). Далее достаточно выбрать все объекты и обнаружить в окне Object Info N 3D Ploygons, что будет означать готовность к конвертации. 

4) После выбора всех плоскостей жмякаем на наш скрипт и заполняем один диалог. В конце — короткая сводка по видимому выделению: сколько 3D Polygon выбрано, сколько из них записано, сколько пропущено, и короткая причина по пропущенным. Раньше счётчик «dropped» врал: критерий SEL=TRUE захватывает объекты, которые остались выделенными внутри групп и символов, хотя в Object Info их не видно. На чертеже зала таких легко набираются сотни, хотя экспортировались только видимые полигоны. Теперь берётся VSEL, то же видимое выделение, что считает Object Info. Группу скрипт не разворачивает: выдели сами 3D Polygon. Старые счетчики по-прежнему спрятаны за DEBUG_EXPORT = True в начале скрипта. Если Skipped не ноль, часть видимых полигонов в файл не попала. Будь внимателен при импорте в AC, плоскостей может не хватать.

5) Имя из диалога — это и имя файла (`Имя.dbacv`; если такой файл уже есть, будет `Имя_001.dbacv`), и имя плоскости внутри .dbacv. ArrayCalc показывает атрибут Name у каждого RoomObject. Раньше туда писалось время экспорта, например `143022_1_1`. Теперь пишется выбранное имя с теми же номерами: `Audience_1_1` — номер полигона и номер треугольника. Пустое имя: если выделен ровно один 3D Polygon и у него есть имя, берётся оно; иначе `Plane_` и текущее время, как раньше назывался сам файл. Символы, которые нельзя класть в имя файла (`\ / : * ? " < > |`, управляющие, а также служебные имена Windows вроде CON), заменяются. Кириллица из имени не вырезается: на неё сработает то же предупреждение про путь.

6) Процесс и алгоритм триангуляции в данной версии простой и незамысловатый, поэтому работает только с выпуклыми многоуголниками (пожалуйста, чекните, что значит выпуклый, а что значит вогнутый многоугольник), постараюсь в след версиях пофиксить. Внутри экспорта, в отличии от AC Exchange, треугольники имеют более аккуратную иерарохию и изначальный цветовой вид, что позволяет пробегаться по ним "стрелочкой" для последующего выбора, группирования и превращения, например, в объект "Обстакл". 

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
| Listening | 1 | Verified. An import of this exporter showed Type "Listening", and ArrayCalc keeps a custom listener height only for this code. |
| Obstacle | 2 | Inferred. In a real ArrayCalc venue, ceilings, rails and bridges are type 2. The notes on that file call it surface / obstacle. |
| Structure | 4 | Inferred. The same venue uses type 4 for `STAGE` and proscenium objects, and d&b describes a permanent stage as a Structure element. |

Code 3 is a real type whose name is still unknown, so it is not used. ArrayCalc has not been checked to confirm that 2 and 4 display as the words Obstacle and Structure.

The closing count uses the visible selection, criteria `((VSEL=TRUE))`. `SEL=TRUE` also returns objects that stay selected inside groups and symbols while the Object Info palette does not show them. That is why a run of 20 visible polygons could report hundreds of dropped planes. The summary is now:

- 3D polygons selected
- Exported (of those, the ones that produced at least one triangle)
- Skipped (visible 3D polygons that produced none), with a short reason, eight lines at most

A visible object that is not a 3D polygon is listed under "Not 3D polygons" and is not called a skipped plane. A selected group is not opened. A polygon that exported only some of its triangles counts as exported and is listed under Incomplete. `DEBUG_EXPORT = True` still appends the old counters.

Inside the `.dbacv`, each triangle is still its own plane (`RoomObject`, `Shape="6"`). Every plane in the file gets the chosen `PlaneType`. The name is `{chosen name}_{polygon number}_{triangle number}`. The project title stays `d&b ArrayCalc Exchange`. Geometry and colors are unchanged.

On macOS, `GetFolder` may return an HFS path (`Volume:Folder:`). The script converts that with `ConvertHSF2PosixPath` before writing. A path that already starts with `/` is left alone. A modern dialog text field only returns 255 characters, so Browse keeps the full path when the field shows only a prefix of it.
