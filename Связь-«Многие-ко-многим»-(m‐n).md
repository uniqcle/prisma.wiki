В реляционных базах данных связь ```m-n``` всегда реализуется через промежуточную таблицу (```join table```). Prisma предлагает два способа её описания: **неявный (implicit)** и явный (explicit).


### Вариант 1: Неявная связь (Implicit)


Подходит, если в промежуточной таблице не нужно хранить никаких дополнительных данных (например, дату назначения категории).

```js
model Post {
  id         Int        @id @default(autoincrement())
  title      String
  // Поле связи: массив категорий. Prisma сама создаст и будет управлять промежуточной таблицей.
  categories Category[]
}

model Category {
  id    Int    @id @default(autoincrement())
  name  String
  // Поле связи: массив постов. Также управляется Prisma.
  posts Post[]
}
```

**Как это работает:** Вы просто описываете массивы с обеих сторон. Prisma автоматически создаст в базе данных скрытую таблицу (например, ```_CategoryToPost```) и будет поддерживать её. Вам не нужно писать для неё модель .


### Вариант 2: Явная связь (Explicit)

Нужна, если вы хотите хранить в промежуточной таблице дополнительную информацию (например, кто назначил категорию и когда).

```js
model Post {
  id         Int                 @id @default(autoincrement())
  title      String
  // Поле связи: указывает на модель промежуточной таблицы.
  categories CategoriesOnPosts[]
}

model Category {
  id    Int                 @id @default(autoincrement())
  name  String
  // Поле связи: также указывает на модель промежуточной таблицы.
  posts CategoriesOnPosts[]
}

// Это и есть явная модель промежуточной таблицы.
// Она связывает Post и Category, но при этом является самостоятельной моделью.
model CategoriesOnPosts {
  post      Post     @relation(fields: [postId], references: [id])
  postId    Int
  category  Category @relation(fields: [categoryId], references: [id])
  categoryId Int
  assignedAt DateTime @default(now()) // Дополнительное поле: когда назначена категория

  // Составной первичный ключ гарантирует уникальность пары postId + categoryId.
  @@id([postId, categoryId])
}
```

**Как это работает:** Вы создаёте третью модель (```CategoriesOnPosts```). С точки зрения базы данных, это две связи 1-n: от Post к промежуточной таблице и от Category к промежуточной таблице. Поэтому в промежуточной таблице обязательны @relation и внешние ключи .



```js
model Like {
  id String @id @default(cuid()) 

  userId String 
  user User @relation(fields: [userId], references: [id], onDelete: Cascade)

  buildId String 
  build Build @relation(fields: [buildId], references: [id], onDelete: Cascade)

  @@unique([userId, buildId])
}
```

```
User (1) ──< (n) Like (n) >── (1) Build
```

* Один ```User``` → много ```Like``` (пользователь лайкает много сборок).

* Один ```Build``` → много ```Like``` (сборку лайкают многие пользователи).

* Каждый ```Like``` → ровно один ```User``` и ровно одна ```Build```.

С точки зрения базы данных — это две связи ```1-n``` (```User→Like``` и ```Build→Like```), которые вместе дают ```m-n``` между ```User``` и ```Build```. ```Like``` — это явная промежуточная модель (explicit join table), потому что у неё есть собственный id и она описана как самостоятельная модель, а не скрытая таблица Prisma.



