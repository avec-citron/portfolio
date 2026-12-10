---
title: "Начало работы с Supabase"
description: "Как создать проект и таблицу в Supabase, настроить доступ к таблице с помощью политик RLS и выполнить запросы к данным через REST API"
---


# Начало работы с Supabase

_Supabase_ — это платформа с открытым исходным кодом для разработки приложений. Она предоставляет управляемую базу данных PostgreSQL, сервис для аутентификации и управления пользователями, хранилище файлов и REST API для работы с данными.

Чтобы начать работу с Supabase:

1. [Создайте таблицу](#create-table).
1. [Создайте политики RLS](#configure-rls).
1. [Создайте пользователя](#create-user).
1. [Получите идентификатор и публичный ключ проекта](#get-project-id-and-api-key).
1. [Сделайте запросы к REST API](#rest-api-requests).


## Перед началом работы {#before-you-begin}

1. [Войдите](https://supabase.com/dashboard/sign-in) в Supabase или [зарегистрируйтесь](https://supabase.com/dashboard/sign-up), если вы еще не зарегистрированы.
1. Перейдите в [панель управления Supabase](https://supabase.com/dashboard/organizations).
1. Выберите организацию.
1. Выберите проект. Если у вас еще нет проекта, создайте его:
    
    1. Нажмите кнопку **New project**.
    1. В поле **Project name** введите имя проекта.
    1. В поле **Database password** введите пароль для базы данных PostgreSQL.
    1. Включите опцию **Enable Data API**, чтобы использовать REST API для доступа к данным проекта.
    1. Нажмите кнопку **Create new project**.


## Создайте таблицу {#create-table}

1. На панели слева выберите пункт **Table editor**.
1. Выберите схему `public`.
1. Нажмите кнопку **+ New Table**.
1. В поле **Name** введите `books`.
1. Включите опцию **Enable Row Level Security (RLS)**, чтобы управлять доступом к таблице на уровне строк с помощью политик.
1. Добавьте столбцы таблицы:
    
    | Имя      | Тип    |
    | -------- | ------ |
    | `id`     | `int8` |
    | `title`  | `text` |
    | `author` | `text` |

    Для столбца `id` включите опции:

    * **Primary Key** — делает столбец первичным ключом.
    * **Is Identity** — включает автоматическую генерацию значений для столбца.

1. Включите опцию **Data API access**, чтобы работать с данными таблицы через REST API.
1. Нажмите кнопку **Save**.


## Создайте политики RLS {#configure-rls}

RLS (_Row-Level Security_) — это механизм PostgreSQL, который позволяет контролировать доступ пользователя к данным на уровне строк. Политики RLS определяют условия доступа при чтении (`SELECT`), добавлении (`INSERT`), изменении (`UPDATE`) и удалении (`DELETE`) строк.


### Создайте политику чтения данных {#configure-rls-read}

1. На панели слева выберите пункт **Database**.
1. В блоке **ACCESS CONTROL** выберите пункт **Policies**.
1. Для таблицы `books` нажмите кнопку **Create policy**.
1. Задайте настройки политики:
    
    * **Policy Name** — `books_select`.
    * **Table on clause** — `public.books`.
    * **Policy Behavior as clause** — `Permissive`.
    * **Policy Command for clause** — `SELECT`.
    * **Target Roles to clause** — `authenticated`.

1. В SQL-редакторе в поле условия `USING` укажите `true`. Это разрешит всем пользователям с ролью `authenticated` читать все записи таблицы `books`.

    Пример:

    ```sql
    create policy "books_select"
    on "public"."books"
    as PERMISSIVE
    for SELECT
    to authenticated
    using (
      true
    );
    ```

1. Нажмите кнопку **Save policy**.


### Создайте политику добавления данных {#configure-rls-insert}

1. На панели слева выберите пункт **Database**.
1. В блоке **ACCESS CONTROL** выберите пункт **Policies**.
1. Для таблицы `books` нажмите кнопку **Create policy**.
1. Задайте настройки политики:
    
    * **Policy Name** — `books_insert`.
    * **Table on clause** — `public.books`.
    * **Policy Behavior as clause** — `Permissive`.
    * **Policy Command for clause** — `INSERT`.
    * **Target Roles to clause** — `authenticated`.

1. В SQL-редакторе в поле условия `WITH CHECK` укажите `true`. Это разрешит всем пользователям с ролью `authenticated` добавлять записи в таблицу `books`.

    Пример:

    ```sql
    create policy "books_insert"
    on "public"."books"
    as PERMISSIVE
    for INSERT
    to authenticated
    with check (
      true
    );
    ```

1. Нажмите кнопку **Save policy**.


## Создайте пользователя {#create-user}

1. На панели слева выберите пункт **Authentication**.
1. В блоке **MANAGE** выберите пункт **Users**.
1. Нажмите кнопку **Add user** и выберите пункт **Create new user**.
1. Задайте настройки пользователя:
    
    * **Email address** — электронная почта пользователя.
    * **User Password** — пароль пользователя.

    Электронная почта и пароль пользователя понадобятся для [получения токена доступа](#rest-api-requests).

1. Включите опцию **Auto confirm user?**, чтобы пропустить подтверждение адреса электронной почты.
1. Нажмите кнопку **Create user**.


## Получите идентификатор и публичный ключ проекта {#get-project-id-and-api-key}

Идентификатор и публичный ключ (Publishable key) проекта понадобятся для [выполнения запросов к REST API](#rest-api-requests).

1. Получите идентификатор проекта:
    
    1. На панели слева выберите пункт **Project Settings**.
    1. В блоке **General settings** скопируйте идентификатор проекта из поля **Project ID**.

1. Получите публичный ключ проекта:
    
    1. В блоке **CONFIGURATION** выберите пункт **API Keys**.
    1. В блоке **Publishable key** скопируйте публичный ключ проекта из поля **default**.


## Сделайте запросы к REST API {#rest-api-requests}

На локальном компьютере выполните следующие команды:

1. Получите токен доступа для выполнения запросов к REST API:

    ```bash
    curl -X POST 'https://<идентификатор_проекта>.supabase.co/auth/v1/token?grant_type=password' \
      -H 'apikey: <публичный_ключ_проекта>' \
      -H 'Content-Type: application/json' \
      -d '{
            "email": "<почта_пользователя>",
            "password": "<пароль>"
          }'
    ```

    В JSON-ответе токен доступа находится в поле `access_token`. По умолчанию срок действия токена — один час. По истечении этого времени токен нужно обновить.

1. Добавьте записи в таблицу `books`:
    
    ```bash
    curl \
      --request POST \
      --header 'apikey: <публичный_ключ_проекта>' \
      --header 'Authorization: Bearer <токен_доступа>' \
      --header 'Content-Type: application/json' \
      --header 'Prefer: return=minimal' \
      --url 'https://<идентификатор_проекта>.supabase.co/rest/v1/books' \
      --data '[
                {
                  "title": "Евгений Онегин",
                  "author": "Александр Пушкин"
                },
                {
                  "title": "Мастер и Маргарита",
                  "author": "Михаил Булгаков"
                },
                {
                  "title": "Преступление и наказание",
                  "author": "Фёдор Достоевский"
                }
              ]'
    ```

1. Получите все записи из таблицы `books`:
    
    ```bash
    curl \
      --request GET \
      --header 'apikey: <публичный_ключ_проекта>' \
      --header 'Authorization: Bearer <токен_доступа>' \
      --url 'https://<идентификатор_проекта>.supabase.co/rest/v1/books?select=*'
    ```

Для взаимодействия с данными через REST API используется PostgREST. Подробнее о синтаксисе запросов к таблицам и представлениям читайте в [документации PostgREST](https://docs.postgrest.org/en/stable/references/api/tables_views.html).