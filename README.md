# Instructions

Параграф 1. О себе!
Здравствуйте, постараюсь кратко изложить о себе, меня зовут Виктор, заранее извиняюсь если будет неудобно чиать, я около года как занимаюсь сборкой АОСП (Легкие прошивки для телефонов)
За это время я успел собрать lineage OS и AICP для Redmi note 10 pro, TWRP (Правда и то, и то, было взято из чужих деревьев, а Miku UI, которое тоже пробовал, даже не смог установить, Error 1), поустанавливать GSI для Galaxy Tab A7 lite (Позже повредил GPT таблицу, восстановить не смог планшет в связи с защитой Samsung в BROM, использовал mtclient), также смог пересобрать ветки для J200H под андроди 8.1 (Правда уперся в то что многие библиотеки были старыми и в итоге телефон на этапе init сваливается в логах), и пробовал собрать Lineage OS 14.1 для Meizu M6t (Тоже провал, OTA)
Если что, часть инструкции с использованием ИИ и гайда ранее https://bookandroid.roker2.xyz/

Параграф 2. Установка системы!
Я использовал Ubuntu 24 для сборки Lineage OS 23.0, а позже 26 для 23.2 (23.Х это ветка Андроид 16), в целом как не перемешивать, ризница незначительная
Вот что нужно установить перед началом работы
```bash
sudo apt update && sudo apt install -y bc bison build-essential ccache curl flex g++-multilib gcc-multilib git git-lfs gnupg gperf imagemagick libncurses-dev libncurses6 libreadline-dev zlib1g-dev libelf-dev liblz4-dev libsdl1.2-dev libssl-dev libxml2-dev libxml2-utils lzop pngcrush rsync schedtool squashfs-tools xsltproc zip lib32z1-dev lib32ncurses-dev
```
Теперь ГИТ:
```bash
sudo apt install git git-lfs -y && git config --global user.email "твой@email.com" && git config --global user.name "Твое Имя"
```
Твое имя заменяем на ваш ник и почту
И ГИТ лфс для скачивания больших файлов:
```bash
sudo apt install -y git-lfs && git lfs install
```
Скачиваем Репо, официальную утилу для скачивания прошивок:
```bash
# Создаем папку для бинарных файлов, если её нет
mkdir -p ~/bin

# Скачиваем сам скрипт repo
curl https://storage.googleapis.com/git-repo-downloads/repo > ~/bin/repo

# Делаем файл исполняемым
chmod a+x ~/bin/repo
```
И делаем файл исполняемым:
```bach
echo "export PATH=~/bin:$PATH" >> ~/.bashrc
source ~/.bashrc
```
Вроде все, но если вылезет ошибка про недостаток пакетов, на данном этапе смело пишите Gemini или GPT с Claud и смело спрашивайте что еще установить

Параграф 3. Скачивание Исходников!
Разобью я его на две части, первая это скачивание lineage os или любой другой по близости АОСП прошивке (Ветки от линеаге могут подойти под многие АОСП с минимальными правками, опять таки, смело спрашивайте ИИ что поправить)
```bash
repo init -u https://github.com/LineageOS/android.git -b lineage-23.2 --git-lfs
```
После того как вы инициализировали прошивку, скачиваем (ВНИМАНИЕ! Если у вас не Lineage OS, где скорость потоков ограниченна -j4, пропишите repo sync -j4. Если брать больше, не все может скачатся. В целом не критическая, но если ставите скачивание ночью, не приятно)
```bash
repo sync
```
Теперь перейдем к скачиванию исходников под устройство, основные это kernel, vendor и device tree, но в целом включая них обычно выходит 6 веток)
Первым делом скачиваем device tree (Спрашиваем у Gemini или заходим по ссылке https://github.com/LineageOS/ и ищем там кодовое имя своего устройства).
ВНИМАНИЕ! Имя устройства смотрим сами (У каждого телефона оно свое, если вашего нету... Вам понадобится оф прошивка и некоторые инструменты что бы вынуть ядро boot.img, device tree и т.д., отдельная тема, можете поискать на гитхабе для своего телефона и при помощи ИИ самому переделать, процесс долгий, но веселый, потом надо будет правда логи вынимать и фиксить, adb pull /tmp/recovery.log ./recovery.log)
```bash
git clone https://github.com/LineageOS/android_device_xiaomi_sweet.git -b lineage-23.2 device/xiaomi/sweet
```
Далее ядро (В целом со всем осталньым ситуация аналогична, ищем для вашего устройства и скачиваем. Я бы рекомендовал если неизвестно что качать, качаем девайс трее и там какие зависимости вылезут уже на ходу качать. если что можете в дивеси трее посмотреть lineage.dependencies)
```bash
git clone https://github.com/LineageOS/android_kernel_xiaomi_sm6150.git -b lineage-23.2 kernel/xiaomi/sm6150
```
Vendor и прочее (Важное о Вендоре, они содержат библиотеки которые содержат драйвера сторонних производителей. Так, на будущее):
```bash
git clone https://github.com/TheMuppets/proprietary_vendor_xiaomi_sm6150-common.git -b lineage-23.2 vendor/xiaomi/sm6150-common
```
```bash
git clone https://github.com/LineageOS/android_hardware_xiaomi.git -b lineage-23.2 hardware/xiaomi
```
```bash
git clone https://github.com/LineageOS/android_device_xiaomi_sm6150-common.git -b lineage-23.2 device/xiaomi/sm6150-common
```
```bash
git clone https://github.com/TheMuppets/proprietary_vendor_xiaomi_sweet.git -b lineage-23.2 vendor/xiaomi/sweet
```
Собственно для моего редми ноте 10 про это все.
Если бы я мог в паре слов описать этап скачивания исходников по простому: качаем дерево device/производитель/кодовое имя, запускаем сборку (О командах запуска ниже) и уже по мере ошибок пишем ИИ и он говорит что еще докачать. Единственное что понадобиться, уметь искать в интернете на гитхабе ветки (ИИ может часто ошибаться, да и на гитхабе много кастомных деревьев и ядер, некоторые из которых точно стоит попробовать позже)
ВАЖНО! Обязательно смотрем на версии веток: Lineage OS23=Android 16, 22=15, QPR1-4 - это квартальные релизы, та самая 23.Х (QPR4 = 23.2).

Параграф 4. Запуск сборки!
Вот вы и, я надеюсь, скачали все ветки (Этап трудный, но если что спрашиваем у ИИ или по теме/форуме вашего устройства. Да, есть для многих устройств темы в телеграме или на 4пда, реддит или XDA Developers тоже подойдет, но там больше англ)
Но перед началом сборки важно уточнить, что скорее всего у вас будет нехватка памяти (Современные ноутбуки в основном на 8-16-32 ГБ, но этого мало)
Если у вас вылезет ошибка памяти (memory):
```bash
sudo swapoff -a  # Отключаем старый своп, если он мал
sudo dd if=/dev/zero of=/swapfile bs=1G count=80                        
sudo chmod 600 /swapfile
sudo mkswap /swapfile
sudo swapon /swapfile
```
Теперь сама сборка, в последних андроидах начиная с 15 нужно писать еще и версию квартального релиза и продукт:
Запускаем сборку:
```bash
. build/envsetup.sh
```
Теперь вместо моего sweet ставим имя вашего устройства и версии (23.2 = qpr4, A16=baklava, bp4a, ap4a это андроид 15, bp2a это 23.0)
```bash
lunch lineage_sweet-bp4a-userdebug
```
Если все прошло без ошибок, поздравляю, если есть ошибка, скорее всего вы скачали не из той версии (Проверьте), внимательно посмотрите строку PRODUCT_NAME := lineage_sweet в файле lineage_ваше устройство.mk. Также AndroidProduct.mk, имя того что вы собираете должно совпадать: PRODUCT_MAKEFILES := \
    $(LOCAL_DIR)/lineage_sweet.mk

И запускаем сборку:
```bash
mka bacon
```
Это чаще всего, но есть и специфические вроде Miku UI: Make diva
Тут на фантазию разработчиков.

Это вроде все, надеюсь было полезно, вот то что может вам потом помочь (Я пока не совсем знаю как пользоватся, но оставлю тут для вас на размышление):
https://nopenopeguy.github.io/rbe - сайт для создания сборков через интернет через телефон




