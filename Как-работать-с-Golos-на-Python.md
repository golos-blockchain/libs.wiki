## Создание бота\скрипта\шлюза

Необходим Python версии не ниже 3.6.1, но не 4.0.0 и выше.

### Установка Python и инструментов для сборки

Чтобы установить Python на **Linux** и не приходилось собирать его из исходного кода, добавьте этот репозиторий:
```sh
sudo add-apt-repository ppa:deadsnakes/ppa
```
Затем используйте эти команды:
```sh
sudo apt-get update
sudo apt-get install python3.7 python3.7-dev python3.7-venv
```
(Пакет **-dev** нужен для сборки python-golos. А пакет **-venv** для установки pip.)  
Установите pip:
```sh
python3.7 -m ensurepip
```
Готово.

#### Windows

Если у вас Windows, используйте [эту](https://www.python.org/downloads/windows/) страницу. Найдите там самую новую версию, которая имеет ссылку типа "Download Windows installer (64-bit)". В случае, если Windows 32-битный и этот установщик не работает, используйте "Download Windows installer (32-bit)".  
**Важно:** при установке обязательно отметьте флажок "Add Python to PATH", чтобы Python был доступен из PowerShell (терминала). Если вы установили Python без этого флажка, переустановите Python.

Затем необходимо установить Microsoft Visual Studio не ниже 2015, а рекомендуется 2019 (https://visualstudio.microsoft.com/visual-cpp-build-tools/ и выбрать пункт "Классические приложения C++", остальное по умолчанию). Это необходимо для работы библиотеки python-golos.

Кроме того, необходимо установить OpenSSL.

#### macOS

Bспользуйте [эту](https://www.python.org/downloads/macos/) страницу, а затем выполните [эти](https://github.com/golos-blockchain/lib-python#homebrew-build-prereqs) инструкции.

### Создание скрипта

1. Создайте папку hellogolospy
2. Установите библиотеку python-golos, а также ее зависимости (библиотеку appdirs):
```sh
python3.7 -m pip install python-golos appdirs
```
или (Windows)
```sh
python -m pip install python-golos appdirs
```
Библиотеки устанавливаются для всей системы (в site-packages), а не в конкретную папку.  
3. Создайте скрипт:
```python
#!/usr/bin/env python3
from golos.steem import Steem

steem = Steem('wss://api-full.golos.id/ws')
print('Connected to GOLOS successfully!')

dgp = steem.get_dynamic_global_properties()
print(dgp['head_block_number'])
```