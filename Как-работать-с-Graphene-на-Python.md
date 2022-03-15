## Создание бота\скрипта\шлюза

Рекомендуется Python версии 3.7.

### Установка Python и инструментов для сборки

Чтобы установить Python на **Linux** и не приходилось собирать его из исходного кода, добавьте этот репозиторий:
```sh
sudo add-apt-repository ppa:deadsnakes/ppa
```
Затем используйте эти команды:
```sh
sudo apt-get update
sudo apt-get install python3.7 python3.7-dev python3.7-venv libffi-dev
```
(Пакет **-dev** нужен для сборки python-bitshares. А пакет **-venv** для установки pip. Пакет libffi-dev нужен для подписывания операций в python-bitshares)  
Установите pip:
```sh
python3.7 -m ensurepip
```
Установите cffi:
```sh
python3.7 -m pip install cffi
```
Готово.

#### Windows

Если у вас Windows, используйте [эту](https://www.python.org/downloads/windows/) страницу. Найдите там самую новую версию, которая имеет ссылку типа "Download Windows installer (64-bit)". В случае, если Windows 32-битный и этот установщик не работает, используйте "Download Windows installer (32-bit)".  
**Важно:** при установке обязательно отметьте флажок "Add Python to PATH", чтобы Python был доступен из PowerShell (терминала). Если вы установили Python без этого флажка, переустановите Python.

Затем необходимо установить Microsoft Visual Studio не ниже 2015, а рекомендуется 2019 (https://visualstudio.microsoft.com/visual-cpp-build-tools/ и выбрать пункт "Классические приложения C++", остальное по умолчанию). Это необходимо для работы библиотеки python-bitshares.

Кроме того, необходимо установить OpenSSL.

#### macOS

Используйте [эту](https://www.python.org/downloads/macos/) страницу.

### Установка библиотеки python-bitshares

Нужен именно форк от Graphene. Его нет в pip, нужно собирать самостоятельно. Для этого выполните следующие команды:

```sh
git clone https://github.com/graphene-blockchain/python-bitshares
cd python-bitshares
python3.7 setup.py install --user
```
или (Windows)
```sh
python setup.py install --user
```
Библиотеки устанавливаются для всей системы (в site-packages), а не в конкретную папку.  

### Создание скрипта

Создайте скрипт test.py со следующим содержимым:

```python
#!/usr/bin/env python3
from bitshares import BitShares
from bitshares.blockchain import Blockchain

print('Connecting...')

bs = BitShares(
    'wss://gph.lexai.host/',
    nobroadcast=True,
    bundle=True,
)

print('Processing...')

blockchain = Blockchain()
print(blockchain.get_current_block_num())
```

Запустите его (Linux);
```sh
python3.7 test.py
```
(Windows):
```sh
python test.py
```