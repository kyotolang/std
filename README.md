**[English](#english) | [Русский](#russian)**

---

<a id="english"></a>
# Kyoto Standard Library (EN)

This repository contains the standard library modules for the [Kyoto programming language](https://github.com/kyoto-lang/kyoto).  
The library provides basic string manipulation, dynamic buffers, I/O operations, and low‑level memory utilities.

All modules are written in Kyoto and can be imported with the `import` statement.  
Functions marked as `unsafe` must be called inside an `unsafe` block (or an `unsafe` function).

## Table of Contents
- [`std::string`](#stdstring)
- [`std::buffer`](#stdbuffer)
- [`std::io`](#stdio)
- [`unsafe::mem`](#unsafemem)
- [Notes](#notes)

### `std::string`

A string is a struct containing a pointer to bytes (`data: *u8`) and a length (`length: i64`).  
It is not necessarily null‑terminated.

#### Struct

```kyoto
struct string {
    private data: *u8;
    private length: i64;
}
```

#### Functions

| Function | Description |
|----------|-------------|
| `size(text: string) -> i64` | Returns the number of bytes in the string. |
| `byte_at(text: string, index: i64) -> i64` | Returns the byte at `index`, or `-1` if out of bounds. |
| `equals(left: string, right: string) -> i64` | Returns `1` if both strings have the same length and bytes, otherwise `0`. |
| `bytes(text: string) -> *u8` | **Unsafe.** Returns the raw byte pointer. |
| `from_i64(value: i64) -> string` | Converts a signed 64‑bit integer to its decimal string representation. |
| `from_i32(value: i32) -> string` | Same as `from_i64`. |
| `from_u8(value: u8) -> string` | Same as `from_i64`. |
| `concat(left: string, right: string) -> string` | Allocates a new string by concatenating `left` and `right`. |
| `strlen(s: *u8) -> i64` | **Unsafe.** Computes the length of a null‑terminated C string. |
| `strcmp(left: *u8, right: *u8) -> i64` | **Unsafe.** Compares two null‑terminated C strings. |

#### Example

```kyoto
import std::string;
import std::io;

function main() {
    val greeting = string::concat("Hello, ", "world!");
    io::println(greeting);

    val num_str = string::from_i64(123);
    io::print("Number: ");
    io::println(num_str);

    if (string::equals(greeting, "Hello, world!") == 1) {
        io::println("Strings match!");
    }
}
```

### `std::buffer`

A growable byte buffer with a pointer (`data`), current length (`length`), and capacity (`capacity`).  
When appending bytes, the buffer automatically doubles its capacity if needed.

#### Struct

```kyoto
struct buffer {
    private data: *u8;
    private length: i64;
    private capacity: i64;
}
```

#### Functions

| Function | Description |
|----------|-------------|
| `new() -> *buffer` | Allocates a new buffer with an initial capacity of 16 bytes. |
| `size(value: *buffer) -> i64` | Returns the current length (number of bytes written). |
| `append(value: *buffer, byte: u8) -> i64` | Appends a single byte and returns the new length. Grows the buffer if necessary. |
| `get(value: *buffer, index: i64) -> i64` | Returns the byte at `index`, or `-1` if out of bounds. |

#### Example

```kyoto
import std::buffer;
import std::io;
import std::string;

function main() {
    val buf = buffer::new();
    buffer::append(buf, 72); // 'H'
    buffer::append(buf, 101); // 'e'
    buffer::append(buf, 108); // 'l'
    buffer::append(buf, 108); // 'l'
    buffer::append(buf, 111); // 'o'

    io::print("Buffer contents: ");
    var i = 0;
    while (i < buffer::size(buf)) {
        io::print(string::from_i64(buffer::get(buf, i)));
        i = i + 1;
    }
    io::println("");
}
```

### `std::io`

Basic input/output operations using Linux x86‑64 system calls.

#### Functions

| Function | Description |
|----------|-------------|
| `write(fd: i64, buf: *u8, len: i64) -> i64` | **Unsafe.** Writes `len` bytes from `buf` to file descriptor `fd` (syscall 1). |
| `print(text: string) -> i64` | Writes `text` to standard output without a trailing newline. Returns bytes written or a negative error. |
| `println(text: string) -> i64` | Same as `print` but appends a newline. |
| `exit(status: i64) -> void` | Exits the process with the given status code (syscall 60). |

#### Example

```kyoto
import std::io;

function main() {
    io::print("Hello, ");
    io::println("World!");
    io::exit(0);
}
```

### `unsafe::mem`

Low‑level memory operations. All functions are `unsafe`.

#### Functions

| Function | Description |
|----------|-------------|
| `memcpy(dst: *u8, src: *u8, len: i64) -> *u8` | Copies `len` bytes from `src` to `dst`. Returns `dst`. |
| `memset(dst: *u8, value: u8, len: i64) -> *u8` | Sets `len` bytes starting at `dst` to `value`. Returns `dst`. |

#### Example

```kyoto
import unsafe::mem;

function zero_buffer(ptr: *u8, len: i64) {
    unsafe {
        mem::memset(ptr, 0, len);
    }
}
```

### Notes

- **Memory management** – the standard library uses `alloc` to request memory from the runtime. There is no automatic garbage collection; allocations are permanent for the lifetime of the process (or until manually freed, which is not yet exposed).
- **Safety** – functions marked `unsafe` can cause memory corruption or undefined behaviour if used incorrectly. Always validate pointers and lengths.
- **Platform** – `std::io` and the underlying `syscall` intrinsic currently target Linux x86‑64 only.

---

<a id="russian"></a>
# Стандартная библиотека Kyoto (RU)

Этот репозиторий содержит модули стандартной библиотеки для [языка программирования Kyoto](https://github.com/kyoto-lang/kyoto).  
Библиотека предоставляет базовые функции для работы со строками, динамическими буферами, вводом/выводом и низкоуровневыми операциями с памятью.

Все модули написаны на Kyoto и могут быть импортированы с помощью оператора `import`.  
Функции, помеченные как `unsafe`, должны вызываться внутри блока `unsafe` (или внутри `unsafe` функции).

## Оглавление
- [`std::string` (Строки)](#stdstring-ru)
- [`std::buffer` (Буферы)](#stdbuffer-ru)
- [`std::io` (Ввод/вывод)](#stdio-ru)
- [`unsafe::mem` (Память)](#unsafemem-ru)
- [Примечания](#notes-ru)

<a id="stdstring-ru"></a>
### `std::string`

Строка — это структура, содержащая указатель на байты (`data: *u8`) и длину (`length: i64`).  
Она не обязательно должна заканчиваться нулевым символом (null‑terminated).

#### Структура

```kyoto
struct string {
    private data: *u8;
    private length: i64;
}
```

#### Функции

| Функция | Описание |
|----------|-------------|
| `size(text: string) -> i64` | Возвращает количество байт в строке. |
| `byte_at(text: string, index: i64) -> i64` | Возвращает байт по индексу `index` или `-1`, если индекс вне диапазона. |
| `equals(left: string, right: string) -> i64` | Возвращает `1`, если обе строки имеют одинаковую длину и байты, иначе `0`. |
| `bytes(text: string) -> *u8` | **Unsafe.** Возвращает сырой указатель на байты. |
| `from_i64(value: i64) -> string` | Преобразует знаковое 64-битное целое в его десятичное строковое представление. |
| `from_i32(value: i32) -> string` | То же самое, что `from_i64`. |
| `from_u8(value: u8) -> string` | То же самое, что `from_i64`. |
| `concat(left: string, right: string) -> string` | Выделяет память и возвращает новую строку, объединяя `left` и `right`. |
| `strlen(s: *u8) -> i64` | **Unsafe.** Вычисляет длину C-строки (завершающейся нулем). |
| `strcmp(left: *u8, right: *u8) -> i64` | **Unsafe.** Сравнивает две C-строки. |

#### Пример

```kyoto
import std::string;
import std::io;

function main() {
    val greeting = string::concat("Привет, ", "мир!");
    io::println(greeting);

    val num_str = string::from_i64(123);
    io::print("Число: ");
    io::println(num_str);

    if (string::equals(greeting, "Привет, мир!") == 1) {
        io::println("Строки совпадают!");
    }
}
```

<a id="stdbuffer-ru"></a>
### `std::buffer`

Растущий байтовый буфер с указателем (`data`), текущей длиной (`length`) и емкостью (`capacity`).  
При добавлении байтов буфер автоматически удваивает свою емкость, если это необходимо.

#### Структура

```kyoto
struct buffer {
    private data: *u8;
    private length: i64;
    private capacity: i64;
}
```

#### Функции

| Функция | Описание |
|----------|-------------|
| `new() -> *buffer` | Выделяет новый буфер с начальной емкостью 16 байт. |
| `size(value: *buffer) -> i64` | Возвращает текущую длину (количество записанных байт). |
| `append(value: *buffer, byte: u8) -> i64` | Добавляет один байт и возвращает новую длину. При необходимости увеличивает буфер. |
| `get(value: *buffer, index: i64) -> i64` | Возвращает байт по индексу `index` или `-1`, если индекс вне диапазона. |

#### Пример

```kyoto
import std::buffer;
import std::io;
import std::string;

function main() {
    val buf = buffer::new();
    buffer::append(buf, 72); // 'H'
    buffer::append(buf, 101); // 'e'
    buffer::append(buf, 108); // 'l'
    buffer::append(buf, 108); // 'l'
    buffer::append(buf, 111); // 'o'

    io::print("Содержимое буфера: ");
    var i = 0;
    while (i < buffer::size(buf)) {
        io::print(string::from_i64(buffer::get(buf, i)));
        i = i + 1;
    }
    io::println("");
}
```

<a id="stdio-ru"></a>
### `std::io`

Базовые операции ввода/вывода с использованием системных вызовов Linux x86‑64.

#### Функции

| Функция | Описание |
|----------|-------------|
| `write(fd: i64, buf: *u8, len: i64) -> i64` | **Unsafe.** Записывает `len` байт из `buf` в файловый дескриптор `fd` (системный вызов 1). |
| `print(text: string) -> i64` | Выводит `text` в стандартный поток вывода без добавления перевода строки. Возвращает количество записанных байт или отрицательный код ошибки. |
| `println(text: string) -> i64` | То же, что и `print`, но добавляет перевод строки в конце. |
| `exit(status: i64) -> void` | Завершает процесс с заданным кодом состояния (системный вызов 60). |

#### Пример

```kyoto
import std::io;

function main() {
    io::print("Привет, ");
    io::println("Мир!");
    io::exit(0);
}
```

<a id="unsafemem-ru"></a>
### `unsafe::mem`

Низкоуровневые операции с памятью. Все функции являются `unsafe`.

#### Функции

| Функция | Описание |
|----------|-------------|
| `memcpy(dst: *u8, src: *u8, len: i64) -> *u8` | Копирует `len` байт из `src` в `dst`. Возвращает `dst`. |
| `memset(dst: *u8, value: u8, len: i64) -> *u8` | Заполняет `len` байт, начиная с `dst`, значением `value`. Возвращает `dst`. |

#### Пример

```kyoto
import unsafe::mem;

function zero_buffer(ptr: *u8, len: i64) {
    unsafe {
        mem::memset(ptr, 0, len);
    }
}
```

<a id="notes-ru"></a>
### Примечания

- **Управление памятью** – стандартная библиотека использует `alloc` для запроса памяти у среды выполнения. Автоматической сборки мусора нет; выделенная память остается навсегда (или до тех пор, пока не будет освобождена вручную, что пока не реализовано).
- **Безопасность** – функции, помеченные как `unsafe`, могут вызвать повреждение памяти или неопределенное поведение при неправильном использовании. Всегда проверяйте указатели и длины.
- **Платформа** – `std::io` и базовый системный вызов `syscall` в настоящее время ориентированы только на Linux x86‑64.

---

## Лицензия

См. файл `LICENSE` в корне репозитория Kyoto.