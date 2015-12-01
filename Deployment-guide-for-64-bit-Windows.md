# Краткая инструкция для Windows
## Порядок действий
1. Перед сборкой нужно скачать и установить, если еще отсутствуют:
    * Visual Studio 2013.5 Community https://go.microsoft.com/fwlink/?LinkId=532496&type=ISO&clcid=0x409
    * Qt 5.5 x64 под msvc2013: http://download.qt.io/official_releases/qt/5.5/5.5.1/qt-opensource-windows-x86-msvc2013_64-5.5.1.exe  
    **Внимание!** Нужно запомнить каталог установки, по умолчанию C:\Qt
2. Скачать и распаковать архив репозитория https://github.com/ShunkevichDV/ostis/archive/master.zip (кнопка **Download ZIP**)
3. Запустить командную строку из-под администратора
4. Перейти в подкаталог **scripts\windows** распакованного архива
5. Запустить **bootstrap-ostis-win64.cmd**  
    Когда появится новое окно командной строки, окно с правами администратора можно закрыть

## Сведения, необходимые при установке
* Пароль текущего пользователя
* Каталог установки Qt

## Запуск системы
Из подкаталога **scripts\windows** запустить двойным щелчком скрипты **restart_sctp.cmd** и **run_scweb.cmd**
