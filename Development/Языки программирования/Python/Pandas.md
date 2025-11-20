Библиотека Pandas –  инструмент для анализа и обработки табличных данных.

В Pandas 2 основные высокоуровневые структуры данных:
- DataFrame
- Series

DataFrame - двумерная табличная структура данных. Каждый столбец в таблице может содержать данные различного типа (числа, строки, булевы значения и т.д.). DataFrame поддерживает индексацию, фильтрацию, сортировку, группировку, агрегирования, слияния, объединения и преобразования данных. 

```
data = {'Имя': ['Егор', 'Анна', 'Никита', 'Марина'], 'Возраст': [25, 30, 28, 35], 'Город': ['Москва', 'Самара', 'Ростов', 'Нижний Новгород']}

df = pd.DataFrame(data)

print(df)

Имя Возраст Город 0 Егор 25 Москва 1 Анна 30 Самара 2 Никита 28 Ростов 3 Марина 35 Нижний Новгород
```

Series - одномерная маркированная структура данных, состоящая из индексов и соответствующих значений. В качестве меток могут выступать числа, даты, временные интервалы и строки. Метки позволяют получать доступы к элементам данных по определенным уникальным именам, а не только по индексам.

```
data = [35000, 6000, 3000, 2000]
labels = ['Ноутбуки', 'Мониторы', 'Принтеры', 'Клавиатуры']

series = pg.Series(data, index=labels)

print(series['Принтеры'])

# 3000
```

Работа с трехмерными данными идет с помощью Multiindex в сочетании с DataFrame.

```
# создаем MultiIndex с двумя уровнями index = pd.MultiIndex.from_tuples([('Москва', 'Ноутбуки'), ('Москва', 'Настольные ПК'), ('Санкт-Петербург', 'Ноутбуки'), ('Санкт-Петербург', 'Настольные ПК')]) # создаем DataFrame с MultiIndex data = [[1000, 200000], [3000, 400000], [5000, 600000], [7000, 800000]] df = pd.DataFrame(data, index=index, columns=['Продажи', 'Прибыль']) print(df)
```

Создание Series

```
data1 = [1,2,3,4]
series1 = pd.Series(data1)

data2 = {'А': 10, 'Б': 20, 'В': 30, 'Г': 40, 'Д': 50} series2 = pd.Series(data2)

# создание с индексом
data = [10, 20, 30, 40, 50] index = ['2019', '2020', '2021', '2022', '2023'] series = pd.Series(data, index=index) print(series) print(series['2021']) # вывод: 30 print(series['2023']) # вывод: 50

data = np.array([10, 20, 30, 40, 50]) series = pd.Series(data)

series = pd.Series(range(1, 6), index=['a', 'b', 'c', 'd', 'e'], name='числа')
```


```
df = pd.read_csv('data.csv')
df = pd.read_excel('data.xlsx')

series_1 = dataframe['column_name_1'] series_2 = dataframe['column_name_2'] series_3 = dataframe['column_name_3'] print(series_1) print(series_2) print(series_3)
```

Создание DataFrame

```
data = [['Анна', 25, 'дизайнер'], ['Никита', 30, 'тимлид'], ['Полина', 32, 'бэкендер']] df = pd.DataFrame(data) print(df)

data = {'Имя': ['Егор', 'Полина', 'Ника'], 'Возраст': [35, 30, 35], 'Город': ['Самара', 'Ростов', 'Омск']} df = pd.DataFrame(data) print(df)

data = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]]) df = pd.DataFrame(data, columns=['А', 'Б', 'В']) print(df)

series1 = pd.Series([1, 2, 3], name='XL') series2 = pd.Series([4, 5, 6], name='M') df = pd.DataFrame({series1.name: series1, series2.name: series2}) print(df)

df = pd.read_csv('info.csv') print(df)
```

Основные методы

```
# Чтение данных из файла CSV dataframe = pd.read_csv('data.csv') # Вывод первых 2 строк DataFrame print(dataframe.head(2)) # Вывод последних 2 строк DataFrame print(dataframe.tail(2))
```


Запись в файлы

```
dataframe.to_csv('output.csv', index=False)
dataframe.to_excel('output.xlsx', index=False)
```

Индексация

```

dataframe = pd.DataFrame({'Велосипеды': [100, 200, 350], 'Самокаты': [240, 500, 650]}) print(dataframe.loc[0, 'Велосипеды']) # выводим значение в первой строке и столбце 'Велосипеды' print(dataframe.loc[1]) # выводим вторую строку целиком print(dataframe.loc[:, 'Самокаты']) # выводим столбец 'Самокаты' целиком

# создаем DataFrame dataframe = pd.DataFrame({'Кошки': [400, 500, 600], 'Собаки': [145, 255, 350]}) print(dataframe.iloc[0, 1]) # выводим значение в первой строке и втором столбце print(dataframe.iloc[1]) # выводим вторую строку целиком print(dataframe.iloc[:, 1]) # выводим второй столбец целиком

dataframe = pd.DataFrame({'Фрукты': [150, 250, 350], 'Овощи': [420, 520, 625]}) print(dataframe.at[0, 'Фрукты']) # выводим значение в первой строке и столбце 'Фрукты'

dataframe = pd.DataFrame({'Возраст': [22, 25, 27], 'Зарплата': [70000, 90000, 12000]}) print(dataframe.iat[0, 1]) # выводим значение в первой строке и втором столбце
```


```
dataframe = pd.DataFrame({'Завтрак': [100, 20, 35], 'Обед': [40, 50, 65], 'Ужин': [20, 150, 75]}) # получаем размеры DataFrame с помощью shape print(dataframe.shape

dataframe = pd.DataFrame({'А': [1, 2, 3], 'Б': [4, 5, 6], 'В': [4, 5, 6]}) # удаляем столбцы 'A' и 'B' dataframe_dropped = dataframe.dop(['А', 'В'], axis=1)

dataframe_dropped = dataframe.drop([0, 1], axis=0)

dataframe_sorted = dataframe.sort_values(by='А')

print(dataframe.describe())

dataframe1 = pd.DataFrame({'A': [10, 20, 30, 40], 'B': ['XL', 'L', 'M', 'S']}) dataframe2 = pd.DataFrame({'A': [10, 20, 30, 40], 'C': ['52', '48', '46', '42']}) # объединяем 2 объекта DataFrame на основе столбца 'A' merged_dataframe = pd.merge(dataframe1, dataframe2, on='A') print(merged_dataframe)
```


# Основы работы с библиотекой Pandas

Pandas — это мощная библиотека Python для анализа и обработки табличных данных. Она упрощает работу с данными, предоставляя удобные структуры и методы для их манипуляции. В этой заметке собраны основные понятия, структуры данных, примеры использования Pandas, а также функции для вычисления суммы, среднего и работы с идентификаторами.

## Основные структуры данных

### DataFrame

`DataFrame` — это двумерная табличная структура данных, похожая на таблицу в Excel. Каждый столбец может содержать данные разного типа (числа, строки, булевы значения и т.д.). Поддерживает индексацию, фильтрацию, сортировку, группировку, объединение и преобразование данных.

```python
import pandas as pd

# Создание DataFrame из словаря
data = {
    'Имя': ['Егор', 'Анна', 'Никита', 'Марина'],
    'Возраст': [25, 30, 28, 35],
    'Город': ['Москва', 'Самара', 'Ростов', 'Нижний Новгород']
}
df = pd.DataFrame(data)
print(df)
# Вывод:
#       Имя  Возраст            Город
# 0    Егор       25          Москва
# 1    Анна       30          Самара
# 2  Никита       28          Ростов
# 3  Марина       35  Нижний Новгород
```

### Series

`Series` — это одномерная структура данных с метками (индексами). Она похожа на столбец таблицы или массив с именованными элементами. Индексы могут быть числами, строками, датами и т.д., что позволяет обращаться к данным по меткам.

```python
# Создание Series с пользовательскими метками
data = [35000, 6000, 3000, 2000]
labels = ['Ноутбуки', 'Мониторы', 'Принтеры', 'Клавиатуры']
series = pd.Series(data, index=labels)
print(series)
# Вывод:
# Ноутбуки      35000
# Мониторы       6000
# Принтеры       3000
# Клавиатуры     2000
# dtype: int64

print(series['Принтеры'])  # Вывод: 3000
```

### MultiIndex

Для работы с многомерными данными используется `MultiIndex` в сочетании с `DataFrame`. Это позволяет создавать иерархические индексы для сложных таблиц.

```python
# Создание MultiIndex
index = pd.MultiIndex.from_tuples([
    ('Москва', 'Ноутбуки'),
    ('Москва', 'Настольные ПК'),
    ('Санкт-Петербург', 'Ноутбуки'),
    ('Санкт-Петербург', 'Настольные ПК')
])
data = [[1000, 200000], [3000, 400000], [5000, 600000], [7000, 800000]]
df = pd.DataFrame(data, index=index, columns=['Продажи', 'Прибыль'])
print(df)
# Вывод:
#                                 Продажи  Прибыль
# Москва           Ноутбуки         1000   200000
#                 Настольные ПК     3000   400000
# Санкт-Петербург  Ноутбуки         5000   600000
#                 Настольные ПК     7000   800000
```

## Создание Series

### Различные способы создания Series

```python
# Из списка
data1 = [1, 2, 3, 4]
series1 = pd.Series(data1)
print(series1)
# Вывод:
# 0    1
# 1    2
# 2    3
# 3    4
# dtype: int64

# Из словаря
data2 = {'А': 10, 'Б': 20, 'В': 30, 'Г': 40, 'Д': 50}
series2 = pd.Series(data2)
print(series2)
# Вывод:
# А    10
# Б    20
# В    30
# Г    40
# Д    50
# dtype: int64

# С пользовательским индексом
data = [10, 20, 30, 40, 50]
index = ['2019', '2020', '2021', '2022', '2023']
series = pd.Series(data, index=index)
print(series)
# Вывод:
# 2019    10
# 2020    20
# 2021    30
# 2022    40
# 2023    50
# dtype: int64
print(series['2021'])  # Вывод: 30
print(series['2023'])  # Вывод: 50

# Из NumPy массива
import numpy as np
data = np.array([10, 20, 30, 40, 50])
series = pd.Series(data)
print(series)
# Вывод:
# 0    10
# 1    20
# 2    30
# 3    40
# 4    50
# dtype: int64

# С именем и индексом
series = pd.Series(range(1, 6), index=['a', 'b', 'c', 'd', 'e'], name='числа')
print(series)
# Вывод:
# a    1
# b    2
# c    3
# d    4
# e    5
# Name: числа, dtype: int64
```

## Создание DataFrame

### Различные способы создания DataFrame

```python
# Из списка списков
data = [['Анна', 25, 'дизайнер'], ['Никита', 30, 'тимлид'], ['Полина', 32, 'бэкендер']]
df = pd.DataFrame(data, columns=['Имя', 'Возраст', 'Должность'])
print(df)
# Вывод:
#       Имя  Возраст  Должность
# 0    Анна       25  дизайнер
# 1  Никита       30    тимлид
# 2  Полина       32  бэкендер

# Из словаря
data = {'Имя': ['Егор', 'Полина', 'Ника'], 'Возраст': [35, 30, 35], 'Город': ['Самара', 'Ростов', 'Омск']}
df = pd.DataFrame(data)
print(df)
# Вывод:
#       Имя  Возраст  Город
# 0    Егор       35  Самара
# 1  Полина       30  Ростов
# 2    Ника       35    Омск

# Из NumPy массива
data = np.array([[1, 2, 3], [4, 5, 6], [7, 8, 9]])
df = pd.DataFrame(data, columns=['А', 'Б', 'В'])
print(df)
# Вывод:
#    А  Б  В
# 0  1  2  3
# 1  4  5  6
# 2  7  8  9

# Из Series
series1 = pd.Series([1, 2, 3], name='XL')
series2 = pd.Series([4, 5, 6], name='M')
df = pd.DataFrame({series1.name: series1, series2.name: series2})
print(df)
# Вывод:
#    XL  M
# 0   1  4
# 1   2  5
# 2   3  6

# Из CSV файла
df = pd.read_csv('info.csv')
print(df)
# Вывод: содержимое файла info.csv
```

### Чтение из файлов

```python
# Чтение из CSV
df = pd.read_csv('data.csv')
print(df)
# Вывод: содержимое файла data.csv

# Чтение из Excel
df = pd.read_excel('data.xlsx')
print(df)
# Вывод: содержимое файла data.xlsx
```

### Извлечение Series из DataFrame

```python
df = pd.DataFrame({
    'column_name_1': [1, 2, 3],
    'column_name_2': ['a', 'b', 'c'],
    'column_name_3': [True, False, True]
})
series_1 = df['column_name_1']
series_2 = df['column_name_2']
series_3 = df['column_name_3']
print(series_1)
# Вывод:
# 0    1
# 1    2
# 2    3
# Name: column_name_1, dtype: int64
print(series_2)
# Вывод:
# 0    a
# 1    b
# 2    c
# Name: column_name_2, dtype: object
print(series_3)
# Вывод:
# 0     True
# 1    False
# 2     True
# Name: column_name_3, dtype: bool
```

## Основные методы

### Просмотр данных

```python
# Чтение данных из CSV
dataframe = pd.read_csv('data.csv')

# Первые 2 строки
print(dataframe.head(2))
# Вывод: первые 2 строки таблицы

# Последние 2 строки
print(dataframe.tail(2))
# Вывод: последние 2 строки таблицы
```

### Запись в файлы

```python
# Запись в CSV без индексов
dataframe.to_csv('output.csv', index=False)

# Запись в Excel без индексов
dataframe.to_excel('output.xlsx', index=False)
```

## Индексация

### Использование `.loc` (по меткам)

```python
dataframe = pd.DataFrame({'Велосипеды': [100, 200, 350], 'Самокаты': [240, 500, 650]})
print(dataframe.loc[0, 'Велосипеды'])  # Вывод: 100
print(dataframe.loc[1])  # Вывод: Велосипеды    200
                         #         Самокаты      500
                         #         Name: 1, dtype: int64
print(dataframe.loc[:, 'Самокаты'])  # Вывод: 0    240
                                     #        1    500
                                     #        2    650
                                     #        Name: Самокаты, dtype: int64
```

### Использование `.iloc` (по числовым индексам)

```python
dataframe = pd.DataFrame({'Кошки': [400, 500, 600], 'Собаки': [145, 255, 350]})
print(dataframe.iloc[0, 1])  # Вывод: 145
print(dataframe.iloc[1])  # Вывод: Кошки     500
                          #         Собаки    255
                          #         Name: 1, dtype: int64
print(dataframe.iloc[:, 1])  # Вывод: 0    145
                             #        1    255
                             #        2    350
                             #        Name: Собаки, dtype: int64
```

### Использование `.at` (по меткам, быстрое)

```python
dataframe = pd.DataFrame({'Фрукты': [150, 250, 350], 'Овощи': [420, 520, 625]})
print(dataframe.at[0, 'Фрукты'])  # Вывод: 150
```

### Использование `.iat` (по числовым индексам, быстрое)

```python
dataframe = pd.DataFrame({'Возраст': [22, 25, 27], 'Зарплата': [70000, 90000, 12000]})
print(dataframe.iat[0, 1])  # Вывод: 70000
```

## Манипуляции с данными

### Размеры DataFrame

```python
dataframe = pd.DataFrame({'Завтрак': [100, 20, 35], 'Обед': [40, 50, 65], 'Ужин': [20, 150, 75]})
print(dataframe.shape)  # Вывод: (3, 3) (3 строки, 3 столбца)
```

### Удаление строк или столбцов

```python
dataframe = pd.DataFrame({'А': [1, 2, 3], 'Б': [4, 5, 6], 'В': [4, 5, 6]})

# Удаление столбцов 'А' и 'В'
dataframe_dropped = dataframe.drop(['А', 'В'], axis=1)
print(dataframe_dropped)
# Вывод:
#    Б
# 0  4
# 1  5
# 2  6

# Удаление строк 0 и 1
dataframe_dropped = dataframe.drop([0, 1], axis=0)
print(dataframe_dropped)
# Вывод:
#    А  Б  В
# 2  3  6  6
```

### Сортировка

```python
dataframe = pd.DataFrame({'А': [3, 1, 2], 'Б': [4, 5, 6], 'В': [4, 5, 6]})
dataframe_sorted = dataframe.sort_values(by='А')
print(dataframe_sorted)
# Вывод:
#    А  Б  В
# 1  1  5  5
# 2  2  6  6
# 0  3  4  4
```

### Статистика

```python
dataframe = pd.DataFrame({'А': [1, 2, 3], 'Б': [4, 5, 6], 'В': [4, 5, 6]})
print(dataframe.describe())
# Вывод: статистика (count, mean, std, min, max, квартили) для числовых столбцов
#        А         Б         В
# count  3.0      3.0      3.0
# mean   2.0      5.0      5.0
# std    1.0      1.0      1.0
# min    1.0      4.0      4.0
# 25%    1.5      4.5      4.5
# 50%    2.0      5.0      5.0
# 75%    2.5      5.5      5.5
# max    3.0      6.0      6.0
```

### Сумма, среднее и работа с идентификаторами

```python
dataframe = pd.DataFrame({
    'ID': [101, 102, 103],  # Столбец с уникальными идентификаторами
    'Продажи': [100, 200, 300],
    'Прибыль': [1000, 2000, 3000]
})

# Сумма по столбцам
print(dataframe.sum())
# Вывод:
# ID          306
# Продажи     600
# Прибыль    6000
# dtype: int64

# Сумма по строкам (без ID)
print(dataframe[['Продажи', 'Прибыль']].sum(axis=1))
# Вывод:
# 0    1100
# 1    2200
# 2    3300
# dtype: int64

# Среднее по столбцам
print(dataframe.mean(numeric_only=True))
# Вывод:
# ID         102.0
# Продажи    200.0
# Прибыль   2000.0
# dtype: float64

# Работа с ID (фильтрация по идентификатору)
print(dataframe[dataframe['ID'] == 102])
# Вывод:
#     ID  Продажи  Прибыль
# 1  102      200     2000

# Создание столбца с новыми ID
dataframe['New_ID'] = pd.RangeIndex(1, len(dataframe) + 1)
print(dataframe)
# Вывод:
#     ID  Продажи  Прибыль  New_ID
# 0  101      100     1000       1
# 1  102      200     2000       2
# 2  103      300     3000       3
```

### Объединение DataFrame

```python
dataframe1 = pd.DataFrame({'A': [10, 20, 30, 40], 'B': ['XL', 'L', 'M', 'S']})
dataframe2 = pd.DataFrame({'A': [10, 20, 30, 40], 'C': ['52', '48', '46', '42']})
merged_dataframe = pd.merge(dataframe1, dataframe2, on='A')
print(merged_dataframe)
# Вывод:
#     A   B   C
# 0  10  XL  52
# 1  20   L  48
# 2  30   M  46
# 3  40   S  42
```
