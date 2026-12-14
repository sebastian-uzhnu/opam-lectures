---
sidebar_label: Приклади циклів
sidebar_position: 2
---
# Приклади використання циклів у C#

Цикли дозволяють повторювати певний набір дій. У C# найчастіше використовуються: **for**, **while**, **do...while**.  
Нижче наведено приклади використання для кожного типу.

---

## Приклади циклу for

### 1. Обчислення суми чисел від 1 до 10

```
int sum = 0;
for (int i = 1; i <= 10; i++)
{
    sum += i;
}
Console.WriteLine("Сума чисел: " + sum);
```

### 2. Обчислення факторіалу числа

```
int n = 5;
int fact = 1;
for (int i = 1; i <= n; i++)
{
    fact *= i;
}
Console.WriteLine("Факторіал: " + fact);
```

### 3. Виведення парних чисел

```
for (int i = 2; i <= 10; i += 2)
{
    Console.WriteLine(i);
}
```

### 4. Обчислення середнього арифметичного

```
int n = 5;
int sum = 0;
for (int i = 1; i <= n; i++)
{
    sum += i;
}
Console.WriteLine("Середнє: " + (sum / n));
```

### 5. Зворотний відлік

```
for (int i = 5; i >= 1; i--)
{
    Console.WriteLine("Лічильник: " + i);
}
```

---

## Приклади циклу while

### 1. Підрахунок суми чисел, поки не досягнемо 100

```
int sum = 0;
int i = 1;
while (sum < 100)
{
    sum += i;
    i++;
}
Console.WriteLine("Сума: " + sum);
```

### 2. Знаходження першого числа, кратного 7

```
int number = 1;
while (number % 7 != 0)
{
    number++;
}
Console.WriteLine("Перше кратне 7: " + number);
```

### 3. Виведення чисел до введеного користувачем

```
int limit = 5;
int counter = 1;
while (counter <= limit)
{
    Console.WriteLine(counter);
    counter++;
}
```

### 4. Зворотний відлік до нуля

```
int n = 5;
while (n >= 0)
{
    Console.WriteLine(n);
    n--;
}
```

### 5. Кількість цифр числа

```
int n = 40715;
int digits = 0;
while (n > 0)
{
    digits++;
    n /= 10;
}
Console.WriteLine("Цифр: " + digits);   // 5
```

---

## Приклади циклу do...while

### 1. Виведення чисел від 1 до 5

```
int x = 1;
do
{
    Console.WriteLine(x);
    x++;
}
while (x <= 5);
```

### 2. Запит користувача поки не введе правильний пароль

```
string password;
do
{
    Console.Write("Введіть пароль: ");
    password = Console.ReadLine();
}
while (password != "1234");
Console.WriteLine("Доступ дозволено!");
```

### 3. Обчислення добутку чисел

```
int product = 1;
int num = 1;
do
{
    product *= num;
    num++;
}
while (num <= 5);
Console.WriteLine("Добуток: " + product);
```

### 4. Введення чисел, поки не буде введено 0

```
int value;
do
{
    Console.Write("Введіть число (0 для виходу): ");
    value = int.Parse(Console.ReadLine());
}
while (value != 0);
```

### 5. Лічильник з умовою виходу

```
int count = 0;
do
{
    Console.WriteLine("Крок: " + count);
    count++;
}
while (count < 3);
```

---

## Висновок

Кожен тип циклу має своє призначення:

- **for** — коли відома кількість повторів;
- **while** — коли умова залежить від логіки;
- **do...while** — коли потрібно виконати тіло хоча б один раз.
