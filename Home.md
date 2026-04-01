# LibraryIntigersAndRealNumbers

## Общее описание

**LibraryIntigersAndRealNumbers** - это библиотека классов .NET 8.0, предоставляющая набор методов для работы с числами (целыми и вещественными). Библиотека включает в себя математические операции, проверки чисел, статистические функции и утилиты для работы с коллекциями.

### Основные возможности

- Округление чисел с различной точностью
- Вычисление модуля числа для разных типов данных
- Проверка четности/нечетности чисел
- Проверка вхождения числа в диапазон
- Поиск максимального и минимального значений в массиве
- Вычисление среднего арифметического
- Возведение в степень

### Технологии

- **.NET 8.0** - целевая платформа
- **C# 12.0** - язык программирования
- **MSTest** - фреймворк для тестирования
- **GitHub Actions** - CI/CD

---

## Подробное описание методов библиотеки

### Класс WorkWithNumbers

Класс предоставляет набор методов для работы с числами различных типов (`int`, `float`, `double`).

---

#### Методы

### `RoundNumber(double number)`
Округляет число до ближайшего целого.  
**Параметры:** `number` — число для округления.  
**Исключения:** если число равно `NaN` или бесконечности.

**Пример использования**

```csharp
var numbers = new WorkWithNumbers();

double result = numbers.RoundNumber(5.6);
Console.WriteLine(result);
```

Ожидаемый результат

```
6
```

---

#### `ModuleNumber(double number)`
Возвращает модуль (абсолютное значение) числа.  
**Параметры:** `number` — исходное число.

**Пример использования**

```csharp
var numbers = new WorkWithNumbers();

double result = numbers.ModuleNumber(-12.5);
Console.WriteLine(result);
```

Результат

```
12.5
```

---

#### `ModuleNumber(int number)`
Возвращает модуль целого числа.  
**Параметры:** `number` — исходное целое число.

**Пример использования**

```csharp
var numbers = new WorkWithNumbers();

int result = numbers.ModuleNumber(-7);
Console.WriteLine(result);
```

Результат

```
7
```

---

#### `ModuleNumber(float number)`
Возвращает модуль числа с плавающей точкой.  
**Параметры:** `number` — исходное число.

**Пример использования**

```csharp
var numbers = new WorkWithNumbers();

float result = numbers.ModuleNumber(-3.4f);
Console.WriteLine(result);
```

Результат

```
3.4
```

---

#### `CheckParity(double number)`
Проверяет, является ли число четным.  
**Параметры:** `number` — проверяемое число.

**Пример использования**

```csharp
var numbers = new WorkWithNumbers();

bool result = numbers.CheckParity(8);
Console.WriteLine(result);
```

Результат

```
true
```

---

#### `CheckParity(int number)`
Проверяет, является ли целое число четным.  
**Параметры:** `number` — проверяемое целое число.

**Пример использования**

```csharp
var numbers = new WorkWithNumbers();

bool result = numbers.CheckParity(10);
Console.WriteLine(result);
```

Результат

```
true
```

---

#### `CheckParity(float number)`
Проверяет, является ли число с плавающей точкой четным.  
**Параметры:** `number` — проверяемое число.

**Пример использования**

```csharp
var numbers = new WorkWithNumbers();

bool result = numbers.CheckParity(6f);
Console.WriteLine(result);
```

Результат

```
true
```

---

#### `CheckNonParity(int number)`
Проверяет, является ли целое число нечетным.  
**Параметры:** `number` — проверяемое целое число.

**Пример использования**

```csharp
var numbers = new WorkWithNumbers();

bool result = numbers.CheckNonParity(7);
Console.WriteLine(result);
```

Результат

```
true
```

---

#### `CheckNonParity(double number)`
Проверяет, является ли число нечетным.  
**Параметры:** `number` — проверяемое число.

**Пример использования**

```csharp
var numbers = new WorkWithNumbers();

bool result = numbers.CheckNonParity(9);
Console.WriteLine(result);
```

Результат

```
true
```

---

#### `CheckNonParity(float number)`
Проверяет, является ли число с плавающей точкой нечетным.  
**Параметры:** `number` — проверяемое число.

**Пример использования**

```csharp
var numbers = new WorkWithNumbers();

bool result = numbers.CheckNonParity(5f);
Console.WriteLine(result);
```

Результат

```
true
```

---

#### `Round(double number, int decimals)`
Округляет число до указанного количества знаков после запятой.  
**Параметры:**  
- `number` — число для округления;  
- `decimals` — количество знаков после запятой.  
**Исключения:** если число равно `NaN` или бесконечности, или `decimals` отрицательный.

**Пример использования**

```csharp
var numbers = new WorkWithNumbers();

double result = numbers.Round(5.6789, 2);
Console.WriteLine(result);
```

Результат

```
5.68
```

---

#### `IsInRange(double number, double min, double max, bool inclusive = true)`
Проверяет, входит ли число в указанный диапазон.  
**Параметры:**  
- `number` — проверяемое число;  
- `min` — минимальная граница;  
- `max` — максимальная граница;  
- `inclusive` — включать ли границы в диапазон (по умолчанию `true`).  
**Исключения:** если `min` больше `max`.

**Пример использования**

```csharp
var numbers = new WorkWithNumbers();

bool result = numbers.IsInRange(5, 1, 10);
Console.WriteLine(result);
```

Результат

```
true
```

---

#### `Max(params double[] numbers)`
Возвращает максимальное значение из массива чисел.  
**Параметры:** `numbers` — массив чисел.  
**Исключения:** если массив пустой или равен `null`.

**Пример использования**

```csharp
var numbers = new WorkWithNumbers();

double result = numbers.Max(2, 5, 10, 3);
Console.WriteLine(result);
```

Результат

```
10
```

---

#### `Min(params double[] numbers)`
Возвращает минимальное значение из массива чисел.  
**Параметры:** `numbers` — массив чисел.  
**Исключения:** если массив пустой или равен `null`.

**Пример использования**

```csharp
var numbers = new WorkWithNumbers();

double result = numbers.Min(2, -5, 3);
Console.WriteLine(result);
```

Результат

```
-5
```

---

#### `AvgNum(params double[] numbers)`
Возвращает среднее арифметическое массива чисел.  
**Параметры:** `numbers` — массив чисел.  
**Исключения:** если массив пустой или равен `null`.

**Пример использования**

```csharp
var numbers = new WorkWithNumbers();

double result = numbers.AvgNum(2, 4, 6);
Console.WriteLine(result);
```

Результат

```
4
```

---

#### `PowNumber(double number, double exponent)`
Возводит число в заданную степень.  
**Параметры:**  
- `number` — основание;  
- `exponent` — показатель степени.  

**Исключения:** если число равно `NaN` или бесконечности, или при попытке возвести ноль в неположительную степень.

**Пример использования**

```csharp
var numbers = new WorkWithNumbers();

double result = numbers.PowNumber(2, 3);
Console.WriteLine(result);
```

Результат

```
8
```

---
