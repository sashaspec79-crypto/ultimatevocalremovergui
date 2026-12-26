# UVR 6.0.3 — Russian language pack / Русификатор

[Русский](#русский) · [English](#english)

**SEVER79 / 27KHVSTUDIO** (@sashaspec79-crypto)  
Free community translation of the interface and built-in Help Guide. This is not an official UVR release; the translation is awaiting review in [pull request #2515](https://github.com/Anjok07/ultimatevocalremovergui/pull/2515).

## Русский

### Установка

1. Установите или обновите Ultimate Vocal Remover до [официальной версии 6.0.3](https://github.com/Anjok07/ultimatevocalremovergui/releases/tag/v6.0.3).
2. Откройте [файл русского перевода uvr6_ru.ts](https://github.com/sashaspec79-crypto/ultimatevocalremovergui/blob/ac89559/uvr6/ui/translations/uvr6_ru.ts). Нажмите **Download raw file** (кнопка скачивания исходного файла) и сохраните файл с расширением **.ts**, а не .txt или .html. Скачивать весь репозиторий не нужно.
3. Откройте UVR → **Settings Guide** → **General** → **More Languages** → **Install Language…**.
4. Выберите скачанный `uvr6_ru.ts`. UVR проверит файл и покажет процент перевода. Ознакомьтесь с предупреждением о стороннем переводе; подтвердите установку, если доверяете источнику.
5. На вопрос о переключении языка выберите **Yes**. Если переключить язык позже, используйте список **Language** на странице **General** и выберите русский (установленный язык).

Готово: интерфейс и встроенная справка станут русскоязычными в пределах доступных переводов. Для штатной установки через меню нужен именно файл .ts, а не скомпилированный .qm из PR. Не нужно заменять файлы программы, использовать командную строку или устанавливать дополнительные модели.

### Вернуться к английскому или удалить перевод

Для переключения обратно выберите **English** в списке **Language** на странице **General**. Для удаления откройте **More Languages** → **Remove Русский…** (название зависит от языка интерфейса) и подтвердите удаление. Если русский язык был активен, UVR переключится на английский. Удаляется только установленный языковой пакет; аудиофайлы, модели и программа не удаляются.

### Совместимость и замечания

- Исходный пакет перевода был установлен и открыт в UVR 6.0.3 для Windows. Опубликованный вариант адаптирован к шаблону репозитория и прошёл структурные проверки; отдельная полная проверка этого варианта в нативном Qt 6 и лингвистическая вычитка ещё не завершены.
- Покрытие опубликованного шаблона: 3 257 сообщений. Отдельные строки, системные диалоги Qt и журналы могут оставаться на английском. Совместимость с более ранними или будущими версиями и с macOS не проверена автором.
- Если UVR не принимает файл, не обходите встроенную проверку. Проверьте версию и расширение файла. Сообщите, какой текст остался английским или какая ошибка появилась, указав версию UVR и операционную систему. Замечания по переводу приветствуются.

## English

### Installation

1. Install or update Ultimate Vocal Remover to [official version 6.0.3](https://github.com/Anjok07/ultimatevocalremovergui/releases/tag/v6.0.3).
2. Open the [Russian translation file uvr6_ru.ts](https://github.com/sashaspec79-crypto/ultimatevocalremovergui/blob/ac89559/uvr6/ui/translations/uvr6_ru.ts). Select **Download raw file** and save it with the **.ts** extension, not .txt or .html. There is no need to download the whole repository.
3. In UVR, open **Settings Guide** → **General** → **More Languages** → **Install Language…**.
4. Select the downloaded `uvr6_ru.ts`. UVR checks the file and displays translation coverage. Read the third-party translation warning; confirm installation if you trust the source.
5. Select **Yes** when prompted to switch. To switch later, use the **Language** list on the **General** page and choose Russian (the installed language).

The interface and built-in Help Guide will use Russian wherever translations are available. The built-in installer requires the .ts file, not the compiled .qm file from the PR. No application-file replacement, command-line steps or additional models are required.

### Switch back to English or uninstall

Select **English** in the **Language** list on the **General** page to switch back. To remove the translation, open **More Languages** → **Remove Русский…** (the label depends on the interface language) and confirm. If Russian is currently in use, UVR returns to English. Only the installed language pack is removed; audio files, models and the program are not deleted.

### Compatibility and feedback

- The original language pack was installed and opened in UVR 6.0.3 on Windows. The published revision was aligned with the repository template and passed structural checks; complete native Qt 6 runtime testing and linguistic review of that revision remain pending.
- The published template covers 3,257 messages. Some strings, standard Qt dialogs and logs may remain in English. Earlier or future versions and macOS have not been tested by the translator.
- If UVR rejects the file, do not bypass its built-in checks. Verify the version and file extension. When reporting untranslated text or an error, include the UVR version and operating system. Translation feedback is welcome.

### Sources / Источники

- [Official UVR 6.0.3 release](https://github.com/Anjok07/ultimatevocalremovergui/releases/tag/v6.0.3)
- [UVR 6.0.3 feature guide](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.3/docs/FEATURES.md)
- [Translation contribution #2515](https://github.com/Anjok07/ultimatevocalremovergui/pull/2515)
- [Upstream LICENSE](https://github.com/Anjok07/ultimatevocalremovergui/blob/v6.0.3/LICENSE)

Translation and validation were AI-assisted using ChatGPT. Thanks to Anjok07 and the UVR contributors for their work.
