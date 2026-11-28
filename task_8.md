---
title: "Практическая работа №8 — ООП в Dart"
discipline: "Разработка мобильных приложений"
tags: [dart, oop, flutter, classes, constructors, inheritance, mixins]
---

> **Цель:** изучить основные механизмы объектно-ориентированного программирования в Dart и закрепить их на примерах, близких к архитектуре Flutter-приложений.

> **Структура:** сначала идут пять тематических разделов с выполненными заданиями и иллюстрациями, затем — 50 дополнительных смешанных заданий с результатами выполнения.

# Практическая работа №8. Объектно-ориентированное программирование в Dart

> [!NOTE]
> **Цель работы:** Цель работы — разобраться с объектной моделью Dart и применить ООП на практике: проектировать классы, использовать инкапсуляцию и разные виды конструкторов, строить иерархии наследования, работать с интерфейсами, абстрактными классами, sealed-классами и миксинами.

---

## Содержание

1. [Архитектура ООП в Dart: всё есть объект](#1-архитектура-ооп-в-dart-всё-есть-объект)
2. [Тема 1. Классы, инкапсуляция, методы и геттеры/сеттеры](#тема-1-классы-инкапсуляция-методы-и-геттерысеттеры)
3. [Тема 2. Все виды конструкторов: Named, Initializer List, Factory, Const](#тема-2-все-виды-конструкторов-named-initializer-list-factory-const)
4. [Тема 3. Наследование (extends), полиморфизм и super](#тема-3-наследование-extends-полиморфизм-и-super)
5. [Тема 4. Абстрактные классы, неявные интерфейсы (implements) и Sealed-классы](#тема-4-абстрактные-классы-неявные-интерфейсы-implements-и-sealed-классы)
6. [Тема 5. Миксины (Mixins): композиция поведения через with и on](#тема-5-миксины-mixins-композиция-поведения-через-with-и-on)
7. [50 Смешанных заданий по ООП (Mobile Architecture Focus)](#50-смешанных-заданий-по-ооп)

---

## 1. Архитектура ООП в Dart: всё есть объект

В Dart любая сущность является объектом — экземпляром класса, наследующегося от корневого типа `Object?` (или `Object` для non-nullable значений). Даже числа, функции и `null` являются полноправными объектами.

```
                            ┌────────────────┐
                            │    Object?     │
                            └───────┬────────┘
                                    │
                                    ▼
                            ┌────────────────┐
                            │     Object     │
                            └───────┬────────┘
            ┌───────────────────────┼───────────────────────┐
            ▼                       ▼                       ▼
    ┌──────────────┐        ┌──────────────┐        ┌──────────────┐
    │ Widget (UI)  │        │  Repository  │        │ num, String  │
    └──────────────┘        └──────────────┘        └──────────────┘
```

### Ключевые особенности ООП в Dart

- **Отсутствие ключевых слов public/private/protected:** Видимость ограничивается библиотекой (файлом). Префикс подчеркивания `_` делает класс, поле или метод приватным для текущего файла.
- **Единое наследование классов:** Класс может наследоваться только от одного суперкласса (`extends`).
- **Множественные неявные интерфейсы:** Любой класс неявно определяет интерфейс, содержащий все его публичные поля и методы (`implements`).
- **Миксины (`with`):** Механизм повторного использования кода в нескольких несвязанных иерархиях без проблем множественного наследования (Diamond Problem).

---

## Тема 1. Классы, инкапсуляция, методы и геттеры/сеттеры

### Структура класса

Класс объединяет переменные состояния (поля) и функции, оперирующие этими данными (методы).

### Пример кода

```dart
class BankAccount {
  final String id;
  String owner;

  // Приватное поле (доступно только внутри данного .dart файла)
  double _balance = 0.0;

  BankAccount({required this.id, required this.owner});

  // Геттер для безопасного чтения баланса
  double get balance => _balance;

  // Сеттер с бизнес-валидацией
  set balance(double value) {
    if (value < 0) {
      throw ArgumentError("Баланс счета не может быть отрицательным");
    }
    _balance = value;
  }

  // Бизнес-метод с возвратом логического статуса
  bool withdraw(double amount) {
    if (amount > 0 && _balance >= amount) {
      _balance -= amount;
      return true;
    }
    return false;
  }

  void deposit(double amount) {
    if (amount > 0) {
      _balance += amount;
    }
  }

  // Переопределение метода строкового представления
  @override
  String toString() => "Счет #$id ($owner): ${_balance.toStringAsFixed(2)} ₽";
}

void main() {
  var account = BankAccount(id: "ACC-40817", owner: "Иван Иванов");
  account.deposit(5000);
  account.withdraw(1200);
  print(account); // Вызывает toString()
}
```

### Задания для закрепления

1. **Инкапсулированный термостат:** Создайте класс `Thermostat` с приватным полем `_temperatureCelsius`. Реализуйте геттер температуры в градусах Фаренгейта и сеттер с ограничением диапазона от -50 до +100 °C.

<img width="1920" height="1080" alt="2026-10-30_08-42-26" src="https://github.com/user-attachments/assets/6e3d184b-c5f3-4ac3-8fb0-aa929ddbdc81" />

```dart
class Thermostat {

  double _temperatureCelsius = 0.0;


  double get temperatureFahrenheit => (_temperatureCelsius * 9 / 5) + 32;


  set temperatureCelsius(double value) {
    if (value < -50 || value > 100) {
      throw ArgumentError('Температура должна быть в диапазоне от -50 до +100 °C. Получено: $value');
    }
    _temperatureCelsius = value;
  }
}

void main() {
  var thermostat = Thermostat();
  thermostat.temperatureCelsius = 25.0;
  print('Температура в Фаренгейтах: ${thermostat.temperatureFahrenheit}°F'); // 77.0°F
  
}
```

2. **Счетчик шагов с защитой от скручивания:** Разработайте класс `Pedometer`, где текущие шаги можно только увеличивать через метод `addSteps(int count)`, а уменьшать нельзя.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1bd99980-4428-45b8-b208-9ee6342c2311" />

```dart
class Pedometer {
  int _steps = 0;

 
  int get steps => _steps;

  
  void addSteps(int count) {
    if (count <= 0) {
      
      throw ArgumentError('Количество добавляемых шагов должно быть больше нуля.');
    }
    _steps += count;
  }
}

void main() {
  var pedometer = Pedometer();
  pedometer.addSteps(100);
  pedometer.addSteps(50);
  print('Пройдено шагов: ${pedometer.steps}'); // 150
  
  
}
```

3. **Модель книги с расчетом времени чтения:** Класс `Book` содержит поля названия и числа страниц. Добавьте вычисляемый геттер `estimatedReadingHours`, считающий время из расчета 1 страница в 2 минуты.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5722e02d-f1e3-44b6-94f1-ffddd97d21f8" />

```dart
class Book {
  final String title;
  final int pages;

  Book(this.title, this.pages);


  double get estimatedReadingHours => (pages * 2) / 60;
}

void main() {
  var book = Book('Dart для профи', 300);
  print('Книга: "${book.title}"');

  print('Примерное время чтения: ${book.estimatedReadingHours} часов'); 
}
```

4. **Валидатор пароля в сеттере:** Класс `UserCredentials` с приватным паролем `_passwordHash`. Сеттер принимает сырую строку, проверяет ее длину (\(\ge 8\) символов) и сохраняет псевдо-хэш.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3f004263-1f5c-48ca-8fcb-9608c5804cf1" />

```dart
import 'dart:convert';

class UserCredentials {
  String? _passwordHash;

  String? get passwordHash => _passwordHash;

  
  set password(String rawPassword) {
    if (rawPassword.length < 8) {
      throw ArgumentError('Пароль должен содержать минимум 8 символов.');
    }
    
   
    _passwordHash = base64Encode(utf8.encode(rawPassword));
  }
}

void main() {
  var user = UserCredentials();
  user.password = 'supersecret123';
  print('Сохраненный хэш: ${user.passwordHash}');
  
  
}
```

5. **Статический счетчик экземпляров:** Добавьте в класс `DeviceSession` статическое поле `static int activeSessionsCount`, которое увеличивается при создании каждого нового объекта.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/0def82b8-a749-4eda-9810-543b23cd2482" />

```dart
class DeviceSession {
  
  static int activeSessionsCount = 0;

  
  DeviceSession() {
  
    activeSessionsCount++;
  }
}

void main() {
  print('Начальное количество сессий: ${DeviceSession.activeSessionsCount}'); 
  
  var session1 = DeviceSession();
  var session2 = DeviceSession();
  var session3 = DeviceSession();
  
  print('Количество сессий после создания трех объектов: ${DeviceSession.activeSessionsCount}');
}
```

---

## Тема 2. Все виды конструкторов: Named, Initializer List, Factory, Const

Dart предоставляет одну из самых выразительных систем конструкторов среди современных языков программирования.

### Сравнительная таблица конструкторов

| Тип конструктора         | Синтаксис                              | Назначение                                   | Flutter-контекст                          |
| :----------------------- | :------------------------------------- | :------------------------------------------- | :---------------------------------------- |
| **Генеративный**         | `User(this.name, this.age);`           | Быстрое связывание параметров с полями       | Инициализация State-объектов              |
| **Именованный**          | `User.anonymous() : ...;`              | Несколько способов создания объекта          | `EdgeInsets.all()`, `Color.fromARGB()`    |
| **Список инициализации** | `User(...) : _id = uuid(), super(...)` | Вычисление полей до тела конструктора        | Валидация `assert`, инициализация `final` |
| **Константный**          | `const User(this.name);`               | Создание объектов во время компиляции        | Неизменяемые виджеты (`const Text()`)     |
| **Фабричный**            | `factory User.fromJson(...)`           | Возврат кэшированного экземпляра или подтипа | Парсинг REST API, синглтоны               |

### Пример кода

```dart
class UserModel {
  final int id;
  final String name;
  final String role;
  final DateTime createdAt;

  // 1. Основной генеративный конструктор с именованными аргументами
  const UserModel({
    required this.id,
    required this.name,
    this.role = "User",
    required this.createdAt,
  });

  // 2. Именованный конструктор: Гостевой пользователь
  UserModel.guest()
      : id = 0,
        name = "Гость",
        role = "Guest",
        createdAt = DateTime.now(); // Список инициализации

  // 3. Фабричный конструктор: Парсинг JSON ответа сервера
  factory UserModel.fromJson(Map<String, dynamic> json) {
    if (!json.containsKey("id") || !json.containsKey("name")) {
      throw FormatException("Некорректный JSON пользователя");
    }
    return UserModel(
      id: json["id"] as int,
      name: json["name"] as String,
      role: json["role"] as String? ?? "User",
      createdAt: DateTime.parse(json["createdAt"] as String),
    );
  }

  // 4. Фабричный конструктор с кэшированием (Паттерн Singleton/Multiton)
  static final Map<int, UserModel> _cache = {};
  factory UserModel.cached(int id, String name) {
    return _cache.putIfAbsent(
      id,
      () => UserModel(id: id, name: name, createdAt: DateTime.now()),
    );
  }
}
```

### Задания для закрепления

1. **Именованные конструкторы цвета:** Создайте класс `AppColor` с конструкторами `AppColor.fromHex(String hex)` и `AppColor.fromRGBO(int r, int g, int b, double o)`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1b24f2b5-8808-4f5d-847d-14e11400e3d5" />

```dart
class AppColor {
  String? hex;
  int? r, g, b;
  double? o;

  AppColor.fromHex(this.hex);
  AppColor.fromRGBO(this.r, this.g, this.b, this.o);
}
```

2. **Константная точка на плоскости:** Создайте класс `const Point2D(this.x, this.y)`. Создайте два идентичных константных объекта и убедитесь, что `identical(p1, p2) == true`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/45554526-b15c-4d64-a834-a8cf30409f51" />

```dart
class Point2D {
  final double x;
  final double y;

  const Point2D(this.x, this.y);
}

void main() {
  const p1 = Point2D(1.0, 2.0);
  const p2 = Point2D(1.0, 2.0);
  print(identical(p1, p2) == true); // true
}
```

3. **Список инициализации с assert:** Создайте класс `Rectangle` с полями ширины и высоты. В списке инициализации добавьте проверку `assert(width > 0 && height > 0)`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b7ec7d46-3ae6-48fc-bf01-c2fadd89cf7c" />

```dart
class Rectangle {
  final double width;
  final double height;

  Rectangle(this.width, this.height)
      : assert(width > 0 && height > 0);
}
```

4. **Фабричный синглтон сетевого клиента:** Реализуйте класс `ApiClient` с фабричным конструктором `factory ApiClient()`, гарантированно возвращающим один и тот же приватный экземпляр.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/d0cfddb2-a6b3-4f16-afb0-3327c07364f8" />

```dart
class ApiClient {
  static final ApiClient _instance = ApiClient._internal();

  factory ApiClient() {
    return _instance;
  }

  ApiClient._internal();
}
```

5. **Редирект конструктора (Redirecting constructor):** Напишите класс `Circle(this.radius)` и именованный конструктор `Circle.unit() : this(1.0);`, перенаправляющий вызов на основной.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4b2b764b-078f-4cc8-bebf-acb6811e5af0" />

```dart
class Circle {
  final double radius;

  Circle(this.radius);
  
  Circle.unit() : this(1.0);
}
```

---

## Тема 3. Наследование (extends), полиморфизм и super

Наследование позволяет создавать иерархии типов, переиспользуя логику базовых классов.

```
                     ┌────────────────────────┐
                     │   UiWidget (Базовый)   │
                     ├────────────────────────┤
                     │ + id: String           │
                     │ + render(): void       │
                     └───────────┬────────────┘
                                 │ extends
         ┌───────────────────────┴───────────────────────┐
         ▼                                               ▼
┌──────────────────┐                           ┌──────────────────┐
│   TextWidget     │                           │   ButtonWidget   │
├──────────────────┤                           ├──────────────────┤
│ + text: String   │                           │ + onClick: Void  │
│ + render(): void │                           │ + render(): void │
└──────────────────┘                           └──────────────────┘
```

### Пример кода

```dart
// Базовый класс компонента интерфейса
abstract class BaseScreen {
  final String routeName;
  final bool requiresAuth;

  BaseScreen({required this.routeName, this.requiresAuth = false});

  void onInit() {
    print("[$routeName] Инициализация базовых ресурсов экрана");
  }

  void render();
}

// Дочерний класс экрана настроек
class SettingsScreen extends BaseScreen {
  final bool isDarkModeEnabled;

  SettingsScreen({required this.isDarkModeEnabled})
      : super(routeName: "/settings", requiresAuth: true); // Вызов конструктора предка

  @override
  void onInit() {
    super.onInit(); // Вызов базовой логики
    print("[SettingsScreen] Загрузка локальных предпочтений темы");
  }

  @override
  void render() {
    print("Отрисовка экрана настроек (Темная тема: $isDarkModeEnabled)");
  }
}
```

### Задания для закрепления

1. **Иерархия банковских карт:** Создайте базовый класс `Card` и наследников `DebitCard` (без овердрафта) и `CreditCard` (с лимитом овердрафта).

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/3f0ea649-f797-4317-93ec-e390254193ab" />

```dart
class Card {
  double balance;

  Card(this.balance);

  void withdraw(double amount) {
    if (amount <= balance) {
      balance -= amount;
      print('Успешно снято $amount. Баланс: $balance');
    } else {
      print('Недостаточно средств.');
    }
  }
}

class DebitCard extends Card {
  DebitCard(double balance) : super(balance);
}

class CreditCard extends Card {
  double overdraftLimit;

  CreditCard(double balance, this.overdraftLimit) : super(balance);

  @override
  void withdraw(double amount) {
    if (amount <= balance + overdraftLimit) {
      balance -= amount;
      print('Успешно снято $amount. Баланс: $balance');
    } else {
      print('Превышен лимит овердрафта.');
    }
  }
}
```

2. **Полиморфный список виджетов:** Создайте список `List<BaseScreen>` и в цикле вызовите метод `render()` для каждого элемента независимо от конкретного подтипа.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/62ccdc74-4d6c-4289-b5ef-1e0a938143da" />

```dart
abstract class BaseScreen {
  void render();
}

class HomeScreen extends BaseScreen {
  @override
  void render() {
    print('Rendering HomeScreen');
  }
}

class ProfileScreen extends BaseScreen {
  @override
  void render() {
    print('Rendering ProfileScreen');
  }
}

void main() {
  List<BaseScreen> screens = [
    HomeScreen(),
    ProfileScreen(),
  ];

  for (var screen in screens) {
    screen.render();
  }
}
```

3. **Использование super-параметров (Dart 2.17+):** Перепишите конструктор наследника с использованием компактного синтаксиса `SubClass({required super.id, super.title});`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/80dc0494-e067-4686-a51d-e3633a712607" />

```dart
class Parent {
  final int id;
  final String? title;

  Parent({required this.id, this.title});
}

class SubClass extends Parent {
  SubClass({required super.id, super.title});
}

```

4. **Ковариантный параметр метода (`covariant`):** Покажите пример сужения типа аргумента в переопределенном методе подкласса с помощью ключевого слова `covariant`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/ff9a3078-8353-475b-9e27-d6e56fe218f4" />

```dart
class Animal {
  void interact(Animal other) {
    print('Животное взаимодействует с животным');
  }
}

class Dog extends Animal {
  @override
  void interact(covariant Dog other) {
    print('Собака взаимодействует с собакой');
  }
}
```

5. **Предотвращение переопределения через `@nonVirtual`:** Создайте метод критической проверки лицензии в базовом классе и запретите его изменение в наследниках.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/16ed52a1-e367-4394-b1f3-5ca7af62bef2" />

```dart
import 'package:meta/meta.dart';

class BaseProduct {
  @nonVirtual
  void verifyLicense() {
    print('Лицензия проверена. Доступ разрешен.');
  }
}

class ProProduct extends BaseProduct {
  // Попытка переопределить метод verifyLicense() 
  // вызовет ошибку на этапе анализа кода.
}


```

---

## Тема 4. Абстрактные классы, неявные интерфейсы (implements) и Sealed-классы

### Разница между `extends` и `implements`

| Критерий         | `extends` (Наследование)   | `implements` (Реализация интерфейса)                |
| :--------------- | :------------------------- | :-------------------------------------------------- |
| **Количество**   | Строго один класс          | Множество классов через запятую                     |
| **Тела методов** | Наследуются по умолчанию   | **Не наследуются!** Обязательно переопределить всё  |
| **Поля**         | Наследуются поля и геттеры | Поля воспринимаются как контракты геттеров/сеттеров |

### Sealed-классы (Изолированные иерархии в Dart 3+)

Модификатор `sealed` гарантирует, что все возможные наследники класса объявлены **в том же самом файле**. Это позволяет компилятору проверять исчерпываемость выражений `switch` (Exhaustiveness checking) без необходимости ветки `default`.

### Пример кода (Архитектура состояния экрана / MVI / BLoC)

```dart
// Изолированное состояние экрана каталога товаров
sealed class CatalogState {}

class CatalogLoadingState extends CatalogState {}

class CatalogDataState extends CatalogState {
  final List<String> products;
  CatalogDataState(this.products);
}

class CatalogErrorState extends CatalogState {
  final String errorMessage;
  CatalogErrorState(this.errorMessage);
}

// Рендерер UI с исчерпывающим сопоставлением с шаблонами
String renderStateUi(CatalogState state) {
  // Компилятор гарантирует, что рассмотрены ВСЕ возможные состояния!
  return switch (state) {
    CatalogLoadingState() => "Показ спиннера загрузки...",
    CatalogDataState(:final products) => "Каталог: найдено ${products.length} товаров",
    CatalogErrorState(:final errorMessage) => "Ошибка: $errorMessage (Показать кнопку повтора)",
  };
}
```

### Задания для закрепления

1. **Контракт локального кэша:** Объявите интерфейс `StorageService` с методами `save(String key, String val)`, `read(String key)`, `delete(String key)`. Реализуйте класс `MemoryStorageService` через `implements`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/c4bd8c64-abae-446a-8a31-f58e65833eee" />

```dart
abstract interface class StorageService {
  void save(String key, String val);
  String? read(String key);
  void delete(String key);
}

class MemoryStorageService implements StorageService {
  final Map<String, String> _storage = {};

  @override
  void save(String key, String val) {
    _storage[key] = val;
  }

  @override
  String? read(String key) {
    return _storage[key];
  }

  @override
  void delete(String key) {
    _storage.remove(key);
  }
}
```

2. **Множественная реализация интерфейсов:** Создайте класс `SmartTv`, реализующий сразу два несвязанных интерфейса: `Displayable` и `NetworkConnectable`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/02c5cec7-c0b8-4c80-88d0-3c969dbad3d1" />

```dart
abstract interface class Displayable {
  void display();
}

abstract interface class NetworkConnectable {
  void connect();
}

class SmartTv implements Displayable, NetworkConnectable {
  @override
  void display() {}

  @override
  void connect() {}
}
```

3. **Sealed-иерархия авторизации:** Создайте `sealed class AuthState` с наследниками `Unauthenticated`, `Authenticating`, `Authenticated(User user)` и `AuthFailed(String reason)`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/706747bf-0c4b-41c0-a4ed-59f2e1f848c2" />

```dart
class User {}

sealed class AuthState {}

class Unauthenticated extends AuthState {}

class Authenticating extends AuthState {}

class Authenticated extends AuthState {
  final User user;
  Authenticated(this.user);
}

class AuthFailed extends AuthState {
  final String reason;
  AuthFailed(this.reason);
}
```

4. **Модификатор `base class`:** Создайте класс `base class Engine`, гарантирующий, что сторонние библиотеки смогут только наследовать его (`extends`), но не смогут реализовать его как чистый интерфейс (`implements`).

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/dd195c7f-1586-4577-ace6-d5663591033b" />

```dart
base class Engine {
  void start() {}
}
```

5. **Модификатор `interface class`:** Создайте чистый интерфейсный контракт, исключающий прямое наследование реализации вне родной библиотеки.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/a5a83b7f-4b79-4109-89ad-9ef70e5f52f6" />

```dart
interface class DeviceContract {
  void initialize() {}
}
```

---

## Тема 5. Миксины (Mixins): композиция поведения через with и on

Миксин (`mixin`) — это блок кода, содержащий поля и методы, который можно подмешать в класс без использования классического наследования.

### Синтаксис и правила

- Объявляется ключевым словом `mixin Name { ... }`.
- Подмешивается к классу оператором `with Name`.
- Миксины не могут объявлять генеративные конструкторы (их нельзя создать через `new` или `Name()`).
- Ограничение применимости: `mixin Name on TargetClass` означает, что подмешать данный миксин можно **только** в класс, являющийся наследником `TargetClass`.

### Пример кода

```dart
// 1. Простой миксин логирования жизненного цикла
mixin LoggingMixin {
  void logAction(String action) {
    print("[LOG - ${DateTime.now().toIso8601String()}] Действие: $action");
  }
}

// 2. Миксин валидации с ограничением на класс формы
abstract class FormElement {
  String get tag;
}

mixin ValidationMixin on FormElement {
  bool validateNotNull(dynamic value) {
    if (value == null) {
      print("Элемент $tag не прошел проверку: поле обязательно!");
      return false;
    }
    return true;
  }
}

// 3. Класс поля ввода, объединяющий базовый класс и оба миксина
class EmailInput extends FormElement with LoggingMixin, ValidationMixin {
  @override
  final String tag = "EmailField";

  void onUserSubmitted(String? email) {
    logAction("Пользователь нажал Submit");
    if (validateNotNull(email)) {
      logAction("Email валиден: $email");
    }
  }
}
```

### Задания для закрепления

1. **Миксин сериализации в JSON:** Создайте миксин `JsonPrintable`, добавляющий любому классу метод `printAsJson()`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/5bee927d-3804-4909-8d9e-3c4715e2775c" />

```dart
import 'dart:convert';

mixin JsonPrintable {
  void printAsJson() {
    print(jsonEncode(this));
  }
}
```

2. **Ограничение миксина на ChangeNotifier:** Создайте миксин `AutoDisposer on ChangeNotifier`, добавляющий флаг `bool isDisposed` и проверяющий его в методах.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/bed1e1a8-1b56-4d66-8f1b-6e0e8cb8f4a5" />

```dart
class ChangeNotifier {
  void notifyListeners() {}
  void dispose() {}
}

mixin AutoDisposer on ChangeNotifier {
  bool isDisposed = false;

  @override
  void notifyListeners() {
    if (!isDisposed) {
      super.notifyListeners();
    }
  }

  @override
  void dispose() {
    isDisposed = true;
    super.dispose();
  }
}
```

3. **Аналитический трекер кликов:** Напишите миксин `AnalyticsTracker` с методом `trackEvent(String eventName)` и примените его к классу кнопки `CustomButton`.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/1b4109ec-5d37-4c02-9c21-bbbe2c428b4f" />

```dart
mixin AnalyticsTracker {
  void trackEvent(String eventName) {
    print('Tracked event: $eventName');
  }
}

class CustomButton with AnalyticsTracker {
  void onClick() {
    trackEvent('button_clicked');
  }
}
```

4. **Порядок линеаризации миксинов:** Создайте класс с двумя миксинами, реализующими одинаковый метод `execute()`. Покажите на практике, метод какого миксина выполнится первым (принцип правого приоритета).

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/b39e49ab-1ac1-4b2f-b300-58dc702cd6ae" />

```dart
mixin MixinA {
  void execute() => print('MixinA');
}

mixin MixinB {
  void execute() => print('MixinB');
}

class MixedClass with MixinA, MixinB {}

void main() {
  MixedClass().execute();
}
```

5. **Миксин кэширования вычислений:** Создайте миксин `MemoizationMixin`, сохраняющий результаты тяжелых математических функций в словарь по строковому ключу аргументов.

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/dfea7ef7-5f51-4356-ac8e-e77b88e244b5" />

```dart
mixin MemoizationMixin {
  final Map<String, dynamic> _cache = {};

  dynamic memoize(String key, dynamic Function() computation) {
    if (_cache.containsKey(key)) {
      return _cache[key];
    }
    final result = computation();
    _cache[key] = result;
    return result;
  }
}

class MathSolver with MemoizationMixin {
  int heavyCalculation(int n) {
    return memoize('heavy_$n', () {
      int sum = 0;
      for (int i = 0; i < n * 1000000; i++) {
        sum += i;
      }
      return sum;
    });
  }
}
```

---

---

# 50 дополнительных заданий по ООП
Эти практические задачи охватывают типовые ситуации разработки Flutter-приложений: модели данных, интерфейсы, сетевое взаимодействие, состояние интерфейса, аналитику и безопасность.

## Раздел 1: Модели данных, DTO и конструкторы
### Неизменяемая карточка товара (Immutable Product): Создайте константную модель товара с обязательными полями, расчетом цены со скидкой и валидацией неотрицательной стоимости в списке инициализации.
<img width="1856" height="697" alt="image" src="https://github.com/user-attachments/assets/4a0790ec-8950-4ab7-8af8-cc9d28aeb7a5" />

### Парсер профиля пользователя с безопасными дефолтами: Реализуйте конструктор User.fromJson(Map<String, dynamic> json) с обработкой отсутствующих полей и защитой от TypeError.
<img width="1899" height="743" alt="image" src="https://github.com/user-attachments/assets/64f94624-c136-4cc9-a9a8-1ebb27426e67" />

### Multiton локалей приложения: Спроектируйте класс AppLocale с фабричным конструктором, возвращающим единственный экземпляр для каждого языка: AppLocale("ru"), AppLocale("en").
<img width="1902" height="751" alt="image" src="https://github.com/user-attachments/assets/52372b9d-f8ed-42bd-b579-4cdecafb5ce6" />

### Модель геоточки с парсингом строки: Класс GeoPoint с именованным конструктором GeoPoint.fromString("55.751244, 37.618423").
<img width="1892" height="733" alt="image" src="https://github.com/user-attachments/assets/6eafe785-7386-4b82-96b7-62a5190bd25a" />

### Конструктор визитки из сущности БД: Напишите фабричный конструктор ContactCard.fromDatabaseRecord(Map<String, Object?> row).
<img width="1887" height="743" alt="image" src="https://github.com/user-attachments/assets/cbcd8f3e-f55f-4004-8a9c-413b7cd7b02b" />

### Клонирование с изменением полей (copyWith): Добавьте метод UserModel copyWith({String? name, String? avatarUrl}) для неизменяемой модели.
<img width="1912" height="745" alt="image" src="https://github.com/user-attachments/assets/ea7ec05b-a2d9-43eb-8a4c-e89438ace121" />

### Конструктор диапазона дат: Класс DateRange(this.start, this.end) со списком инициализации, выбрасывающим AssertionError, если дата окончания раньше даты начала.
<img width="1899" height="709" alt="image" src="https://github.com/user-attachments/assets/3c082bf4-a2e0-4ef4-9d54-371a4a5d50b3" />

### DTO банковской транзакции: Класс TransactionDto с именованными конструкторами для пополнения (TransactionDto.deposit), списания (TransactionDto.withdrawal) и перевода (TransactionDto.transfer).
<img width="1857" height="705" alt="image" src="https://github.com/user-attachments/assets/9cd0059e-66e1-41e1-9196-476d0ba772a3" />

### Парсер конфигурации окружения (Environment): Фабричный конструктор EnvConfig.fromEnvironment(), читающий флаги через const String.fromEnvironment().
<img width="1904" height="737" alt="image" src="https://github.com/user-attachments/assets/b72e7ac7-c2c8-4cf7-83ed-18e725b1be0d" />

### Кастомный оператор эквивалентности: Переопределите оператор == и метод hashCode для класса CartItem на основе совпадения полей productId и selectedSize.
<img width="1904" height="734" alt="image" src="https://github.com/user-attachments/assets/9c4b40ba-b36b-4984-89ca-1277a3239bcc" />

# Блок 2: Наследование и иерархия UI-компонентов

### Иерархия системных уведомлений: Базовый класс InAppNotification (таймаут, заголовок) и наследники SuccessNotification, WarningNotification, CriticalAlertNotification с разным цветом и иконкой.
<img width="1851" height="700" alt="image" src="https://github.com/user-attachments/assets/f2a7076c-e662-4845-b982-fa7e63073c70" />

### Компоненты диалоговых окон: Базовый класс BaseDialog с шаблоном отрисовки шапки и подвала, и наследник ConfirmActionDialog с кнопками «Подтвердить» и «Отмена».
<img width="1845" height="688" alt="image" src="https://github.com/user-attachments/assets/b0ce9f60-eead-4134-b148-26174275dd26" />

### Иерархия медиаплееров: Базовый класс MediaPlayer (методы play(), pause(), seek()) и специализированные наследники AudioPlayer и HlsVideoPlayer.
<img width="1847" height="699" alt="image" src="https://github.com/user-attachments/assets/4ee0e17b-7095-42ec-870a-49ca028ce6af" />

### Модели сенсоров смартфона: Базовый класс HardwareSensor и подклассы AccelerometerSensor (оси X, Y, Z) и BarometerSensor (давление в гПа).
<img width="1857" height="690" alt="image" src="https://github.com/user-attachments/assets/072d8dd3-d546-4e59-849d-097cff0336f3" />

### Система тарифов подписки: Базовый класс SubscriptionPlan и наследники MonthlyPlan, AnnualDiscountPlan (скидка 20%) и FamilyPlan (множитель цены за участников).
<img width="1860" height="695" alt="image" src="https://github.com/user-attachments/assets/3d74c1c4-9e7a-46d3-8980-235247121ab2" />

### Слои графического редактора: Базовый класс CanvasLayer (прозрачность, видимость, z-index) и подклассы VectorLayer, RasterBitmapLayer, TextLayer.
<img width="1842" height="690" alt="image" src="https://github.com/user-attachments/assets/4562a1e1-b0f3-4201-a3a3-cc98780ad657" />

### Иерархия платежных шлюзов: Базовый класс PaymentGateway с защищенным методом логирования и наследники SbpGateway (Система быстрых платежей) и BankCardGateway.
<img width="1904" height="730" alt="image" src="https://github.com/user-attachments/assets/a777de92-b7c6-4c92-9cc5-ad3c6e9a0df4" />

### Экраны онбординга: Базовый экран обучающего тура с кнопкой пропуска и конкретные шаги с уникальными иллюстрациями.
<img width="1833" height="687" alt="image" src="https://github.com/user-attachments/assets/3e3117d3-4570-4045-946f-a4e51bf5a28e" />

### Кастомная кнопка с состояниями: Базовый класс WidgetButton и подкласс AsyncLoadingButton, отображающий индикатор загрузки при активном асинхронном действии.
<img width="1911" height="748" alt="image" src="https://github.com/user-attachments/assets/2d9fdd9a-4a96-4d27-b115-893ffa1d35ee" />

### Иерархия логгеров приложения: Базовый класс AppLogger и подклассы ConsoleLogger (форматированный вывод в терминал) и FileCrashLogger (запись на диск).
<img width="1896" height="743" alt="image" src="https://github.com/user-attachments/assets/81c17992-109b-4ac1-adee-1c6a77511b13" />

# Блок 3: Абстрактные контракты, интерфейсы и репозитории

### Репозиторий каталога товаров (Repository Pattern): Объявите интерфейс ProductRepository с методами Future<List<Product>> getAll(), Future<Product> getById(int id) и создайте две реализации: NetworkProductRepository и MockProductRepository.
<img width="1907" height="741" alt="image" src="https://github.com/user-attachments/assets/24d50a56-f320-470a-97dd-7d711ccf9b77" />

### Интерфейс биометрической аутентификации: Спроектируйте интерфейс BiometricAuthService с методами canAuthenticate() и authenticate(). Напишите реализацию-заглушку для тестов.
<img width="1864" height="682" alt="image" src="https://github.com/user-attachments/assets/275ea563-410d-486f-b49b-abc4ad1ce8b4" />

### Шифрование пользовательских данных: Интерфейс CryptoService с методами encrypt(String plainText) и decrypt(String cipherText). Реализуйте класс AesCryptoService.
<img width="1864" height="698" alt="image" src="https://github.com/user-attachments/assets/7862bfa9-50cc-4387-835a-b12f4a81fd0e" />

### Контракт аналитического провайдера: Интерфейс AnalyticsProvider с методом logEvent(String name, Map<String, Object> params). Реализуйте множественную отправку через класс CompositeAnalyticsProvider.
<img width="1853" height="703" alt="image" src="https://github.com/user-attachments/assets/fe7f4c15-4857-4b11-8e08-802a42f66afb" />

### Интерфейс геолокатора: Спроектируйте контракт получения координат устройства с поддержкой стрима обновлений позиции Stream<GeoPoint> get positionStream.
<img width="1906" height="729" alt="image" src="https://github.com/user-attachments/assets/3e1e3c8c-f3d1-4af6-baff-634678372da6" />

### Служба локальных уведомлений: Интерфейс NotificationSender с методами отправки мгновенных и отложенных системных пушей.
<img width="1860" height="688" alt="image" src="https://github.com/user-attachments/assets/e8e19fde-f8a3-4dfe-bc02-9fe4482a926a" />

### Контракт синхронизатора баз данных: Абстрактный класс DataSyncEngine с абстрактными методами fetchRemoteDelta() и applyLocalChanges().
<img width="1891" height="740" alt="image" src="https://github.com/user-attachments/assets/5e9466df-82c2-44f7-a669-8998e1bcd3f1" />

### Провайдер сетевого статуса: Интерфейс ConnectivityService с геттером bool isOnline и стримом событий потери интернета.
<img width="1894" height="735" alt="image" src="https://github.com/user-attachments/assets/02f624d9-9277-4e38-ab74-b1ee8fbeca19" />

### Хранилище ключ-значение (KeyValueStorage): Спроектируйте интерфейс с обобщенными методами T? read<T>(String key) и Future<void> write<T>(String key, T value).
<img width="1902" height="746" alt="image" src="https://github.com/user-attachments/assets/67257f7b-fae8-4781-b83a-252871645834" />

### Интерфейс экспортера отчетов: Контракт ReportExporter с реализациями PdfReportExporter и ExcelReportExporter.
<img width="1909" height="752" alt="image" src="https://github.com/user-attachments/assets/3da48033-b07a-4416-9051-c776527a9b50" />

# Блок 4: Миксины и повторное использование функционала

### Миксин дебаунса событий (Anti-Spam Click): Миксин DebounceMixin, предотвращающий повторный вызов одного и того же действия чаще чем раз в 500 мс.
<img width="1903" height="744" alt="image" src="https://github.com/user-attachments/assets/0820be6d-a555-41bf-a3ce-1b5e62bde070" />

### Миксин восстановления состояния экрана (RestorationMixin): Миксин, автоматически сохраняющий текстовые поля ввода при сворачивании приложения.
<img width="1866" height="688" alt="image" src="https://github.com/user-attachments/assets/2d090641-011c-460d-ab7a-9f797fc8a346" />

### Миксин проверки сетевого соединения: Миксин NetworkAwareMixin, внедряющий в презентер экрана проверку доступности интернета перед выполнением любого запроса.
<img width="1909" height="760" alt="image" src="https://github.com/user-attachments/assets/4f7cfb92-9367-4b3d-837c-5b22555295fc" />

### Миксин форматирования цен и валют: Миксин CurrencyFormatterMixin, предоставляющий готовый метод преобразования чисел в красивый денежный формат.
<img width="1911" height="747" alt="image" src="https://github.com/user-attachments/assets/2a2a3303-2d00-48fa-95c8-267454a94752" />

### Миксин таймера автообновления: Миксин PeriodicRefreshMixin, запускающий периодический опрос сервера каждые 30 секунд при активном экране.
<img width="1858" height="703" alt="image" src="https://github.com/user-attachments/assets/ad056635-8d39-40de-8a73-a6aa8a00ae31" />

### Миксин валидации паспортных данных: Миксин PassportValidationMixin с методами строгой проверки серии, номера и кода подразделения.
<img width="1904" height="735" alt="image" src="https://github.com/user-attachments/assets/b930b138-20da-4654-91f2-97b7d5d37855" />

### Миксин анимации затухания (FadeAnimationController): Подмешиваемый контроллер управления прозрачностью элемента от 0.0 до 1.0.
<img width="1904" height="741" alt="image" src="https://github.com/user-attachments/assets/5e789f28-025a-47a1-869f-59c742f170aa" />

### Миксин переключения темы: Миксин, предоставляющий экрану быстрый доступ к текущей цветовой палитре (темная/светлая).
<img width="1909" height="747" alt="image" src="https://github.com/user-attachments/assets/a9b9a99b-f077-4e1b-b57b-5bfef5da8c7c" />

### Миксин глубоких ссылок (DeepLinkHandlerMixin): Миксин, парсящий входящие URI-схемы приложения и открывающий целевые экраны.
<img width="1866" height="702" alt="image" src="https://github.com/user-attachments/assets/63e6e59e-13e4-4aa7-9673-82e4eedf50c5" />

### Миксин аудита действий администратора: Подмешиваемый модуль, отправляющий критические действия модератора на выделенный сервер безопасности.
<img width="1913" height="740" alt="image" src="https://github.com/user-attachments/assets/d2b1dbe9-a482-4d68-a7bc-ca3b195748c2" />

# Блок 5: Современные модификаторы классов и архитектурные стейты

### Sealed-состояние корзины интернет-магазина: Создайте sealed class CartState с состояниями: CartEmpty, CartLoading, CartLoaded(List<Item> items, double total), CartCheckoutError(String error). Напишите функцию обработки состояний через исчерпывающий switch.
<img width="1902" height="732" alt="image" src="https://github.com/user-attachments/assets/04f830c5-03aa-4ae0-bafa-5960416ca10f" />

### Sealed-иерархия сетевого ответа (Result Pattern): Реализуйте sealed class Result<T> с подтипами Success<T>(final T data) и Failure<T>(final Exception exception).
<img width="1900" height="730" alt="image" src="https://github.com/user-attachments/assets/8289c678-9cf1-4f82-a75a-f80107137515" />

### Архитектура UI-событий экрана логина: Создайте sealed class LoginEvent с событиями LoginEmailChanged(String email), LoginPasswordChanged(String pass), LoginSubmitted.
<img width="1907" height="745" alt="image" src="https://github.com/user-attachments/assets/d8e9f064-0d12-49a4-94e6-d93e05d31e06" />

### Модификатор final class для безопасности криптоключа: Объявите класс final class EncryptionKey, запретив любое его расширение или реализацию вне текущей библиотеки.
<img width="1866" height="663" alt="image" src="https://github.com/user-attachments/assets/b3c2afb2-e09c-4e75-8b10-fcb90693a054" />

### Модификатор interface class для публичного API SDK: Разработайте интерфейсный класс платежного терминала, запретив прямое наследование логики клиентами библиотеки.
<img width="1870" height="691" alt="image" src="https://github.com/user-attachments/assets/fecc7cc2-4d4b-4ade-bb94-78e3f8e16387" />

### Исчерпывающий роутинг экрана через Sealed Route: Спроектируйте sealed class AppRoute для типобезопасной навигации во Flutter.
<img width="1913" height="736" alt="image" src="https://github.com/user-attachments/assets/ca7cb119-9010-447d-a9ea-d5db5a3a32c6" />

### Паттерн «Команда» (Command Pattern): Создайте абстрактный класс Command с методом execute() и undo() для реализации функции отмены действий в редакторе текста.
<img width="1908" height="730" alt="image" src="https://github.com/user-attachments/assets/1008076a-3d16-48f0-b3b2-e4484366e06b" />

### Паттерн «Строитель» (Builder): Реализуйте NotificationBuilder с цепочечными вызовами .setTitle().setBody().setIcon().build().
<img width="1907" height="743" alt="image" src="https://github.com/user-attachments/assets/bf5960e0-41e9-4fde-928f-f2b9c49d39fe" />

### Паттерн «Наблюдатель» (Observer / EventBus): Создайте легковесную шину событий с классами событий и методами подписки/отписки.
<img width="1908" height="741" alt="image" src="https://github.com/user-attachments/assets/d431b301-a5fe-4008-a3d4-d440ef18bf9f" />

### Комплексный архитектурный модуль заказа такси (Production Case)
<img width="1911" height="737" alt="image" src="https://github.com/user-attachments/assets/2a37a3bd-9565-4c06-a3d0-0690320b582d" />
