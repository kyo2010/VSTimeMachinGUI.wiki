# Install voice support for Ubuntu

## Install RHVoice.
sudo add-apt-repository ppa:linvinus/rhvoice
sudo apt-get update
sudo apt-get install speech-dispatcher-rhvoice rhvoice-russian
sudo apt-get install rhvoice-english если нужен и английский
More info -> https://launchpad.net/~linvinus/+archive/ubuntu/rhvoice
## Change a system "say" command.
Create file "say.sh" and copy text:
> echo "$1" | spd-say -o rhvoice -l ru -e -t female1

Сохраняем закрываем.
далее открываем терминал:
sudo chmod +x ZZZ (Делаем файл исполняемым)
sudo rm /usr/bin/say (удаляем старую говорилку)
sudo rm /usr/local/bin/say (удаляем старую говорилку)
sudo cp -i ZZZ /usr/bin/say (добавляем новую говорилку)
sudo ln ZZZ /usr/local/bin/say (делаем линк в системе на новую говорилку)
Где ZZZ полный путь до только что созданного файла.
c. Далее в терминале проверяем, что говорилка работает
Say "ваш текст"
Система произносит Ваш текст.
Если нет, то увы….
2. Делаем ярлык для запуска программы.
a. Создаём пустой файл VS Time Machine
b. Копируем туда:
#!/usr/bin/env xdg-open
[Desktop Entry]
Name=VS Time Mashine
Comment=VS Time Mashine
GenericName=
Keywords=VS Time Mashine; VS; Time; Mashine;
Exec=sh RUN
Terminal=false
Type=Application
Icon=PNG
Path=PATH
Categories=
NoDisplay=false
Сохраняем, закрываем.
Где:
RUN = полный путь до файла run.sh в каталоге с программой
PNG = полный путь до файла vs-logo.png в каталоге с программой
PATH = полный путь к директории программы.
c. Открываем терминал копируем туда:
sudo cp –i XXX "/usr/share/applications/VS Time Mashine"
Готово теперь программу можно запускать из Launcher