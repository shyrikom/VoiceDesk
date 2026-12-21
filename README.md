<img src="VoiceDesk.png" width="88" alt="VoiceDesk">

# VoiceDesk by Burdock

VoiceDesk умеет **записывать текст под диктовку, переводить между русским и английским и читать выделенный текст вслух**. После установки голос и текст обрабатываются на компьютере. Эта бесплатная сборка для Windows предназначена для личного некоммерческого использования.

**[⬇ Скачать VoiceDesk для Windows x64 (170 МБ)](https://github.com/shyrikom/VoiceDesk/releases/latest/download/VoiceDesk-Setup-Online-Packed.exe)** · [История версий](https://github.com/shyrikom/VoiceDesk/releases) · [English](#english)

## Установка

1. Скачайте и запустите `VoiceDesk-Setup-Online-Packed.exe`. Архивы **Source code** не содержат установщика.
2. Следуйте шагам мастера. Нужны Windows x64 и интернет. На новом компьютере мастер скачает до **3,5 ГБ** моделей. Отдельно ставить Ollama или заводить аккаунт не нужно.
3. Откройте **VoiceDesk** из меню «Пуск». Значок появится в трее рядом с часами. Двойной щелчок открывает настройки.

Установщик пока без цифровой подписи, поэтому Windows может показать предупреждение. Скачивайте файл с этой страницы. Контрольная сумма SHA-256 указана на [странице релиза](https://github.com/shyrikom/VoiceDesk/releases/latest).

## Одна кнопка для голоса

Выберите режим в настройках на вкладке **Голос и перевод** или правой кнопкой по значку рядом с часами. Режим сохранится. Удерживайте **XButton2** для записи и отпустите для результата.

- **Диктовка** вставляет текст в поле ввода. Для перевода перед вставкой скажите «переведи» в конце фразы. В английском режиме скажите «translate».
- **Перевод** показывает оригинал и перевод в карточке без автоматической вставки. Можно говорить без команды. Микрофон в звонке остаётся включённым.
- **Созвон** работает через виртуальный микрофон VB-CABLE с одной физической гарнитурой. [Установите VB-CABLE](https://vb-audio.com/Cable/) отдельно и перезагрузите Windows. Выберите свой настоящий микрофон в VoiceDesk, а в приложении звонка — **CABLE Output (VB-Audio Virtual Cable)**. Динамиками оставьте наушники. Удерживайте кнопку и дождитесь зелёного сигнала **«Говорите»**. После отпускания голос возвращается в звонок, а перевод появляется в карточке и буфере обмена.

На вкладке **Клавиши** можно сменить кнопки. Перед первым созвоном проверьте слышимость своего голоса и отключение передачи на время перевода в пробном звонке. Если сигнал исчез, прекратите говорить. Прямой захват физического микрофона другим приложением может обойти виртуальный канал.

## Чтение и словарь

| Что сделать | Как |
| --- | --- |
| **Посмотреть значения слова** | Наведите курсор на слово без выделения и нажмите **XButton1**. Нажмите на подходящий вариант, чтобы скопировать его. |
| **Перевести фрагмент** | Выделите текст и удерживайте **XButton1** или **Ctrl + Alt + F10**. |
| **Послушать текст** | Выделите текст и нажмите вторую боковую кнопку **XButton1** или **Ctrl + Alt + F10**. Повторное нажатие остановит чтение. |

Темп, громкость и подсветка меняются на вкладке **Чтение**. В русском режиме читает Ксения, в английском используется Heart при наличии модели Kokoro.

## Если что-то не сработало

- **Мастер не скачивает модели.** Проверьте, открываются ли `huggingface.co`, `registry.ollama.ai` и `github.com`. Если загрузка прервалась, запустите установщик снова.
- **После диктовки текст не вставился.** Если окно сменилось или не принимает вставку, откройте меню значка и выберите **Скопировать последнюю диктовку**.
- **При чтении выделение не движется.** Не все приложения позволяют VoiceDesk менять выделение. Озвучка может продолжаться и без подсветки.
- **Микрофон не слышно.** Проверьте выбранное устройство ввода и разрешение Windows на доступ к микрофону для классических приложений.

После установки диктовка, перевод и чтение работают локально, без отправки голоса или текста в облако. Нашли ошибку или хотите предложить улучшение? [Напишите в Issues](https://github.com/shyrikom/VoiceDesk/issues). Укажите версию VoiceDesk, версию Windows и что пытались сделать. Личный текст и записи прикладывать не нужно.

## English

**[⬇ Download VoiceDesk for Windows](https://github.com/shyrikom/VoiceDesk/releases/latest/download/VoiceDesk-Setup-Online-Packed.exe)** · [Release notes](https://github.com/shyrikom/VoiceDesk/releases)

VoiceDesk is a free Windows utility that types what you say, **translates between Russian and English in both directions**, and reads selected text aloud. After setup, voice and text are processed on your PC. This build is for personal, non-commercial use.

1. Download and run `VoiceDesk-Setup-Online-Packed.exe` on Windows x64. The **Source code** archives don’t contain the installer. Setup requires an internet connection and may download up to **3.5 GB** of models on a new PC. No account or separate Ollama installation is needed. The installer is unsigned, so Windows may show a warning.
2. Open **VoiceDesk** from the Start menu. Double-click its icon near the clock to open settings, then choose **English**.
3. Choose a mode in **Voice & translation** or the tray menu. Hold **XButton2** and release for the result. **Dictation** inserts text. End with **translate** in English or **переведи** in Russian to insert a translation. **Translate** shows both languages in a card without pasting or muting your mic.
4. For **Call** mode, install [VB-CABLE](https://vb-audio.com/Cable/) separately and restart Windows. Select your physical mic in VoiceDesk and **CABLE Output** as the mic in the calling app. Keep Call mode active throughout the call. Hold **XButton2** and wait for the green **Speak now** cue. Release to resume forwarding and see the translation. Test in a practice call before use. Direct capture of the physical mic can bypass the virtual channel.
5. Select text and tap **XButton1** or **Ctrl + Alt + F10** to read aloud. Tap again to stop or hold to translate the selection. Tap **XButton1** over a word with no selection for dictionary results. You can change bindings in **Shortcuts**.

Voice typing, translation, and reading run locally after setup. [Report an issue or suggest a feature](https://github.com/shyrikom/VoiceDesk/issues).
