# Linux Monitoring

Учебный проект по Bash scripting и Linux monitoring, выполненный в рамках School 21.

Проект состоит из нескольких частей: от базовой работы с аргументами командной строки до анализа файловой системы и системного мониторинга.

---

## Stack

- Bash
- Linux (Ubuntu)
- CLI utilities:
  - awk
  - grep
  - find
  - du
  - df
  - free
  - hostnamectl
  - ip
  - md5sum

---

## Features

### Part 1 — Input parameter validation

Скрипт принимает параметр и выводит его в консоль.

Реализовано:

- обработка аргументов командной строки
- проверка на числовой ввод
- валидация параметров

### Run

```bash
cd src/01
bash main.sh hello
```

---

## Part 2 — System information

Скрипт выводит информацию о системе:

- HOSTNAME
- TIMEZONE
- USER
- OS
- DATE
- UPTIME
- IP
- MASK
- GATEWAY
- RAM usage
- disk usage

Дополнительно:

- сохранение результата в файл
- генерация имени файла на основе текущей даты

### Run

```bash
cd src/02
bash main.sh
```

---

## Part 3 — Colored output

Добавлена поддержка цветного вывода через параметры.

### Example

```bash
cd src/03
bash main.sh 1 3 4 5
```

Где:

- 1 — white
- 2 — red
- 3 — green
- 4 — blue
- 5 — purple
- 6 — black

Реализовано:

- настройка цветов
- проверка некорректных значений
- запрет одинакового цвета текста и фона

---

## Part 4 — Config file support

Настройки цветов вынесены в конфигурационный файл.

### Example config

```bash
column1_background=2
column1_font_color=4
column2_background=5
column2_font_color=1
```

### Run

```bash
cd src/04
bash main.sh
```

---

## Part 5 — File system research

Скрипт анализирует директорию и выводит:

- общее количество папок
- количество файлов
- количество:
  - конфигурационных файлов
  - текстовых файлов
  - логов
  - архивов
  - исполняемых файлов
  - символьных ссылок

Также показывает:

- Top 5 largest folders
- Top 10 largest files
- Top 10 executable files
- MD5 hash executable files
- script execution time

### Run

```bash
cd src/05
bash main.sh /var/log/
```

---

## Project structure

```bash
src/
├── 01/
├── 02/
├── 03/
├── 04/
└── 05/
```

---

## What I learned

В рамках проекта практиковал:

- Bash scripting
- Linux CLI
- системный мониторинг
- работу с файлами и директориями
- обработку параметров
- работу с конфигурационными файлами
- автоматизацию рутинных задач

---

## Clone repository

```bash
git clone https://github.com/your_username/linux-monitoring.git
cd linux-monitoring
```
