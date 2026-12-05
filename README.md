«Мне за эту разработку такую премию дадут» (с) инженер Лапенко

Ниже код для первого теста выхода в свет плагина для экспорта Listening Planes напрямую из VW. 
Версии, на которых проходили успешные тесты: VW 2026 Update 3 Win, VW 2025 Update 8 Mac. 

Ввиду моей лени, слабого чувства юмора и полного непонимания происходящего внутри кода, есть ряд особенностей по установке и использованию, которые я постарался изложить ниже в единой куче:

1) Установка осуществляется путем вставки кода по следующему пути Tools -> Pluguins -> Pluguin Manager, вкладка Custom Pluguins ->Command, далее Edit Script, Language -> Python Script. Вставляем код и жмякаем оки.
   Папку экспорта больше не нужно создавать руками и не нужно прописывать в коде. После Listening Height скрипт спрашивает имя, затем папку для .dbacv. Диалоги штатные, одни и те же на Windows и macOS: StrDialog, GetFolder и AlertQuestion.
   Если в выбранной папке или в имени файла есть кириллица или любые другие символы не из ASCII, появится предупреждение: ArrayCalc, особенно на macOS, может не открыть такой файл. Можно выбрать другую папку, сменить имя или продолжить всё равно. Отмена любого диалога останавливает экспорт: файла нет и окна с ошибкой нет.
  Далее понадобится вытащить кнопку вызова скрипта в удобное место. Предлагаю: Tools -> Workspace -> Edit current Workspace. Слева в Commands можно вбить твое имя плагина. Справа раскрываем список, например Tools и переносим плагин в удобное место в списке. Как ты теперь догадался, после сохранения быстрый вызов срипта доступен прямо в выпадающем списке Tools. 

3) Особенности экспортируемых объектов. Данная версия рассчитана на работу с 3D Polygon объектами ТОЛЬКО. Взял я это из своего опыта работы с вектором в подготовительном процессе для ArrayCalc. Обычно я брал 3d poly и обрисовывал нужные мне плоскости в ихначальной модели на новом слое/классе. Далее выгонял эти объекты в скетчап, ну и дальше сам знаешь. 
  Теперь достаточно проследить, чтобы все объекты либо изначально были 3d Polygon (окно Object Info справа поможет тебе определить тип объекита), либо требуется их конвертация. Этот процесс доступен по вызову команды Convert to 3d Poly(после нажатия кнопки F, то есть респект - после "ungroup"). Далее достаточно выбрать все объекты и обнаружить в окне Object Info N 3D Ploygons, что будет означать готовность к конвертации. 

4) После выбора всех плоскостей жмякаем на наш скрипт, выбираем Listening Height, затем имя и папку. В конце — короткая сводка: сколько плоскостей записано и сколько отброшено, и по желанию короткая причина на каждую отброшенную (не больше нескольких строк). Старые счетчики (сколько объектов выделено, сколько треугольников построено, stamp и полный список пропусков) на экран больше не выводятся. Они остаются в коде и показываются, только если в начале скрипта выставить DEBUG_EXPORT = True. Если Planes dropped не ноль, часть выделения в файл не попала. Будь внимателен при импорте в AC, плоскостей может не хватать.

5) Имя из диалога — это и имя файла (`Имя.dbacv`; если такой файл уже есть, будет `Имя_001.dbacv`), и имя плоскости внутри .dbacv. ArrayCalc показывает атрибут Name у каждого RoomObject. Раньше туда писалось время экспорта, например `143022_1_1`. Теперь пишется выбранное имя с теми же номерами: `Audience_1_1` — номер полигона и номер треугольника. Пустое имя: если выделен ровно один 3D Polygon и у него есть имя, берётся оно; иначе `Plane_` и текущее время, как раньше назывался сам файл. Символы, которые нельзя класть в имя файла (`\ / : * ? " < > |`, управляющие, а также служебные имена Windows вроде CON), заменяются. Кириллица из имени не вырезается: на неё сработает то же предупреждение про путь.

6) Процесс и алгоритм триангуляции в данной версии простой и незамысловатый, поэтому работает только с выпуклыми многоуголниками (пожалуйста, чекните, что значит выпуклый, а что значит вогнутый многоугольник), постараюсь в след версиях пофиксить. Внутри экспорта, в отличии от AC Exchange, треугольники имеют более аккуратную иерарохию и изначальный цветовой вид, что позволяет пробегаться по ним "стрелочкой" для последующего выбора, группирования и превращения, например, в объект "Обстакл". 

## Prompts, names, and the final dialog

The script asks for three things, in this order, using Vectorworks' built-in Python dialogs (`vs.StrDialog`, `vs.GetFolder`, `vs.AlertQuestion`):

1. Listening height, as before.
2. A name. It is the file name and the name stored in the `.dbacv`.
3. A folder. `GetFolder` is the native folder picker on both macOS and Windows.

Cancel on any of these dialogs stops the export. Nothing is written and no error dialog is shown.

If the chosen folder or the file name contains a non-ASCII character (Cyrillic included), a warning explains that ArrayCalc can fail to open that path, especially on macOS. The safe button (choose another folder, or change the name when the name itself is the problem) is the default. Continue anyway leaves the path as chosen.

Leaving the name blank uses a default: the object name when exactly one named 3D polygon is selected, otherwise `Plane_` plus the current time (`HHMMSS`), which is the old file name. Characters that are illegal in a file name are replaced. The same sanitized text is what gets written into the file, so the name in ArrayCalc matches the file.

Inside the `.dbacv`, each triangle is still its own listening plane (`RoomObject`, `Shape="6"`, `PlaneType="1"`). ArrayCalc shows that element's `Name` attribute. It used to be the export time plus indexes (`143022_1_1`). It is now `{chosen name}_{polygon number}_{triangle number}`. The project title in the file stays `d&b ArrayCalc Exchange`. Geometry, colors, and listener height are unchanged.

On macOS, `GetFolder` may return an HFS path (`Volume:Folder:`). The script converts that to a POSIX path with `ConvertHSF2PosixPath` before writing. A path that already starts with `/` is left alone.

The closing dialog reports how many planes were written, how many were dropped, and the file path. Planes exported counts selected 3D polygons that produced at least one triangle, not the number of triangles in the file. Planes dropped counts selected objects that produced none, including objects that are not 3D polygons. Each dropped object can include a short reason, eight lines at most, then a count of the rest. A polygon that exported only some of its triangles counts as exported and is listed once under Incomplete. Set `DEBUG_EXPORT = True` at the top of the script to also show the old counters and the full skip log.
