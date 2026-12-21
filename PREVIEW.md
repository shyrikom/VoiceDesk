# VoiceDesk 0.1.6 Preview 3 by Burdock

[Скачать тестовый установщик Windows x64](https://github.com/shyrikom/VoiceDesk/releases/download/v0.1.6-preview.3/VoiceDesk-Setup-Online-Packed.exe) · [Стабильная версия](https://github.com/shyrikom/VoiceDesk/releases/latest)

### Созвон с одним микрофоном

Теперь можно говорить в одну гарнитуру и для разговора, и для перевода. VoiceDesk передаёт звук в виртуальный микрофон, а на время перевода подаёт туда тишину. Камера не нужна. Быстрое двойное нажатие из диктовки убрано.

1. Отдельно установите [VB-CABLE с сайта VB-Audio](https://vb-audio.com/Cable/) и перезагрузите ПК. Для обычной диктовки и чтения этот драйвер не нужен.
2. В VoiceDesk выберите **Голос и перевод → Созвон** и укажите настоящий микрофон. Оставайтесь в этом режиме до конца разговора.
3. В настройках звонка выберите микрофон **CABLE Output (VB-Audio Virtual Cable)**. Динамиками оставьте наушники или колонки. Проверьте в тестовом звонке, что вас слышно.
4. Зажмите кнопку диктовки (обычно XButton2). **Говорите только после зелёного «Говорите» и пока оно видно.** Отпустите после фразы. Звук вернётся автоматически, перевод появится в карточке.

Если сигнал пропал, остановитесь. При сбое проверьте выбор входа в звонке и нажмите «Обновить» в VoiceDesk. При выходе из режима передача через виртуальный микрофон прекращается. В «Диктовке» и «Переводе» защиты звонка нет.

**Ограничения предварительной версии.** Проверены передача тестового сигнала через реальный VB-CABLE, цифровая тишина, возврат звука, отказ при прямом доступе к микрофону и перевод тестовой записи. Реальные разговоры в Discord, Meet и Zoom пока не проверялись. VoiceDesk проверяет локальный канал и активность входов Windows. Другой микрофон, прямой захват и автоматическое переключение приложения могут обойти этот канал. Обнаружение изменений занимает время. Не используйте сборку для конфиденциальных фраз без отдельного отключения звука в звонке.

Личное некоммерческое использование. Установщик без цифровой подписи. Для первой установки нужен интернет и до 3,5 ГБ моделей.

### English

Call mode now uses one physical microphone. Install [VB-CABLE](https://vb-audio.com/Cable/) separately and restart Windows. Select your headset in VoiceDesk → Call, choose **CABLE Output** as the meeting microphone and keep Call mode on throughout the meeting. Hold the dictation key and wait for the green “Speak now” cue. Stop speaking if the cue disappears. Release to resume forwarding and see the translation. Test before use. Live meetings have not been verified. Direct capture or another device can bypass the virtual microphone. Mute in the meeting app for confidential speech.

SHA-256 `0eb89fb6dbf919dd6cab3b46b58b867259ec566e653ecac2763a5d9f83df777e`
