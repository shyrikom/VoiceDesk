# VoiceDesk

Бесплатная утилита для Windows: **диктовка, перевод с русского на английский и обратно, озвучка выделенного текста.** После установки голос и текст обрабатываются на компьютере. Эта сборка предназначена для личного некоммерческого использования.

**[⬇ Скачать VoiceDesk 0.1.4 для Windows](https://github.com/shyrikom/VoiceDesk/releases/download/v0.1.4/VoiceDesk-Setup-Online-Packed.exe)** · [История версий](https://github.com/shyrikom/VoiceDesk/releases) · [English](#english)

## Установка

1. Скачайте и запустите `VoiceDesk-Setup-Online-Packed.exe`. Архивы **Source code** не содержат установщика.
2. Следуйте шагам мастера. Нужны Windows x64 и интернет: на новом компьютере мастер скачает до **3,5 ГБ** моделей. Не нужно отдельно ставить Ollama или заводить аккаунт.
3. Откройте **VoiceDesk** из меню «Пуск». Значок появится в трее рядом с часами. Двойной щелчок открывает настройки.

Установщик пока без цифровой подписи, поэтому Windows может показать предупреждение. Скачивайте файл с этой страницы. Контрольная сумма SHA-256 указана на [странице релиза](https://github.com/shyrikom/VoiceDesk/releases/latest).

## Первые шаги

| Что сделать | Как |
| --- | --- |
| **Надиктовать текст** | Поставьте курсор в поле ввода и удерживайте **XButton2**. Черновик появится у курсора во время речи. Готовый текст вставится после отпускания кнопки. |
| **Сразу вставить перевод** | В русском режиме скажите, например, «Я пришлю файл завтра, переведи». Вставится английский текст. Для перевода в обратную сторону выберите **English**, говорите по-английски и закончите словом **translate**. |
| **Подготовить реплику в Discord** | Быстро нажмите и отпустите **XButton2**, затем нажмите ещё раз с удержанием. После сигнала «Микрофон Discord выключен · говорите» скажите фразу по-русски. Отпустите кнопку, чтобы вернуть микрофон и увидеть английский текст у курсора. Работает с настольным Discord с открытым окном. |
| **Послушать текст** | Выделите текст и нажмите вторую боковую кнопку **XButton1** или **Ctrl + Alt + F10**. Повторное нажатие остановит чтение. |
| **Перевести слово** | Если выделения нет, наведите курсор на английское или русское слово и нажмите **XButton1**. В карточке можно озвучить оригинал и перевод. |

Нет боковых кнопок? Назначьте свои сочетания в **Настройки → Кнопки и клавиши**. Там же можно настроить запуск с Windows; темп и громкость чтения тоже меняются в настройках. В русском режиме читает Ксения, в английском используется Heart.

## Если что-то не сработало

- **Мастер не скачивает модели.** Проверьте, открываются ли `huggingface.co`, `registry.ollama.ai` и `github.com`. Если загрузка прервалась, запустите установщик снова.
- **После диктовки текст не вставился.** Если окно сменилось или не принимает вставку, откройте меню значка и выберите **Скопировать последнюю диктовку**.
- **Переводчик недоступен.** Нажмите **Повторить** в карточке ошибки, чтобы перевести уже сохранённый исходник.
- **Не определяется слово.** Быстрый перевод работает с текстом, который приложение предоставляет средствам доступности Windows. Текст на изображениях не распознаётся.
- **При чтении выделение не движется.** Не все приложения позволяют VoiceDesk менять выделение. Озвучка может продолжаться и без подсветки.
- **Микрофон не слышно.** Проверьте выбранное устройство ввода и разрешение Windows на доступ к микрофону для классических приложений.

После установки диктовка, перевод и чтение работают локально, без отправки голоса или текста в облако. Нашли ошибку или хотите предложить улучшение? [Напишите в Issues](https://github.com/shyrikom/VoiceDesk/issues). Укажите версию VoiceDesk, версию Windows и что пытались сделать. Личный текст и записи прикладывать не нужно.

## English

**[⬇ Download VoiceDesk 0.1.4 for Windows](https://github.com/shyrikom/VoiceDesk/releases/download/v0.1.4/VoiceDesk-Setup-Online-Packed.exe)** · [Release notes](https://github.com/shyrikom/VoiceDesk/releases)

VoiceDesk is a free Windows utility that types what you say, **translates between Russian and English in both directions**, and reads selected text aloud. After setup, voice and text are processed on your PC. This build is for personal, non-commercial use.

1. Download and run `VoiceDesk-Setup-Online-Packed.exe` on Windows x64. The **Source code** archives don’t contain the installer. Setup requires an internet connection and may download up to **3.5 GB** of models on a new PC. No account or separate Ollama installation is needed. The installer is unsigned, so Windows may show a warning.
2. Open **VoiceDesk** from the Start menu. Double-click its icon near the clock to open settings, then choose **English**.
3. **Dictate:** hold mouse button **XButton2** to see a draft as you speak. Release to insert the final wording. **English → Russian:** in English mode, end with **translate**. **Russian → English:** in Russian mode, end with **переведи**.
4. **Listen:** select text and press **XButton1** or **Ctrl + Alt + F10**. Press again to stop. You can change shortcuts in settings. If text wasn't pasted, use **Copy last dictation** in the tray menu.
5. **Word lookup:** with no text selected, hover over an English or Russian word and press **XButton1**. Play either version from the card. The app needs to expose the text through Windows accessibility.
6. **Discord Speak Assist:** tap the dictation button, then press and hold. Wait for Discord mute confirmation, speak Russian, and release to restore your mic and see the English wording. Click outside the result card to close it, or pin it to keep it open.

Voice typing, translation, and reading run locally after setup. [Report an issue or suggest a feature](https://github.com/shyrikom/VoiceDesk/issues).
