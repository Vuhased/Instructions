# Instructions

Параграф 1. О себе!
Здравствуйте, постараюсь кратко изложить о себе, меня зовут Виктор, заранее извиняюсь если будет неудобно чиать, я около года как занимаюсь сборкой АОСП (Легкие прошивки для телефонов)
За это время я успел собрать lineage OS и AICP для Redmi note 10 pro, TWRP (Правда и то, и то, было взято из чужих деревьев, а Miku UI, которое тоже пробовал, даже не смог установить, Error 1), поустанавливать GSI для Galaxy Tab A7 lite (Позже повредил GPT таблицу, восстановить не смог планшет в связи с защитой Samsung в BROM, использовал mtclient), также смог пересобрать ветки для J200H под андроди 8.1 (Правда уперся в то что многие библиотеки были старыми и в итоге телефон на этапе init сваливается в логах), и пробовал собрать Lineage OS 14.1 для Meizu M6t (Тоже провал, OTA)
Если что, часть инструкции с использованием ИИ

Параграф 2. Установка системы!
Я использовал Ubuntu 24 для сборки Lineage OS 23.0, а позже 26 для 23.2 (23.Х это ветка Андроид 16), в целом как не перемешивать, ризница незначительная
Вот что нужно установить перед началом работы
```bash
sudo apt update && sudo apt install -y bc bison build-essential ccache curl flex g++-multilib gcc-multilib git git-lfs gnupg gperf imagemagick libncurses-dev libncurses6 libreadline-dev zlib1g-dev libelf-dev liblz4-dev libsdl1.2-dev libssl-dev libxml2-dev libxml2-utils lzop pngcrush rsync schedtool squashfs-tools xsltproc zip lib32z1-dev lib32ncurses-dev
```
