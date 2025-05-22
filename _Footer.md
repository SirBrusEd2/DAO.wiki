# Руководство пользователя "Task8A-DAO - Управление продуктами и тегами"

## Содержание
1. [Введение](#введение)
2. [Функциональные возможности](#функциональные-возможности)
3. [Требования к системе](#требования-к-системе)
4. [Глоссарий](#глоссарий)
5. [Инструкция по установке](#инструкция-по-установке)
6. [Кодовые примеры](#кодовые-примеры)
7. [Заключение](#заключение)

## Введение
Программа Task8A-DAO представляет собой JavaFX-приложение для управления списком продуктов и их тегов (категорий). Приложение поддерживает работу с различными источниками данных.

## Функциональные возможности
- Управление продуктами:
  - Добавление/редактирование/удаление продуктов
  - Поля: название, количество, тег
- Управление тегами:
  - Добавление новых категорий
- Работа с данными:
  - Поддерживаемые источники:
    - PostgreSQL
    - Excel-файлы
    - In-Memory хранилище
- Поиск и фильтрация:
  - По названию продукта
  - По категориям

Основные элементы:
- Таблица продуктов
- Панель управления (кнопки Добавить/Изменить/Удалить)
- Поле выбора источника данных
- Поле поиска

## Требования к системе
- Java 11 или новее
- Для PostgreSQL:
  - PostgreSQL 12+
  - JDBC драйвер
- Для Excel:
  - Apache POI 5.0+

## Глоссарий
### DAO (Data Access Object)
Паттерн проектирования, который предоставляет абстрактный интерфейс для работы с различными источниками данных:
- PostgresDAO - работа с PostgreSQL (реляционная СУБД), использует JDBC или ORM (Hibernate).
- ExcelDAO - чтение/запись данных в Excel-файлы, поддержка форматов .xlsx и .xls.
- InMemoryDAO - хранение данных в оперативной памяти, использует коллекции Java (List, Map).

### MVC 
Архитектурный паттерн Model-View-Controller, разделяющий приложение на три компонента: модель данных, интерфейс и логику управления 

### JavaFX
Фреймворк для создания графических интерфейсов на Java

### FXML  
XML-формат для описания структуры UI в JavaFX

## Инструкция по установке
1. Убедитесь, что у вас установлена Java 11 или новее.
2. Установите PostgreSQL и настройте JDBC драйвер.
3. Для работы с Excel-файлами скачайте библиотеку Apache POI 5.0+.
4. Клонируйте репозиторий проекта.
5. Импортируйте проект в вашу IDE и запустите.

## Кодовые примеры

### Пример контроллера

```java
package com.example.lab2dao.controller;

import com.example.lab2dao.dao.ExcelProductDaoImpl;
import com.example.lab2dao.dao.PostgresProductDaoImpl;
import com.example.lab2dao.dao.ProductDao;
import com.example.lab2dao.dao.ProductDaoImpl;
import com.example.lab2dao.model.Product;
import javafx.collections.FXCollections;
import javafx.collections.ObservableList;
import javafx.fxml.FXML;
import javafx.scene.control.*;
import javafx.scene.control.cell.PropertyValueFactory;
import javafx.util.Duration;

// Остальной код контроллера

### Пример реализации DAO
package com.example.lab2dao.dao;

import com.example.lab2dao.model.Product;

import java.util.List;

public interface ProductDao {
    void addProduct(Product product);
    void updateProduct(Product product);
    void deleteProduct(Product product);
    List<Product> getAllProducts();
    // Другие методы
}


## Заключение

Программа Task8A-DAO предоставляет мощный инструмент для управления продуктами и тегами с помощью различных источников данных. Она поддерживает легко расширяемую архитектуру благодаря использованию паттерна DAO и архитектуры MVC.