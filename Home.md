Система проектирования прикладных решений (СППР) предназначена для проектирования прикладных решений (конфигураций) на платформе «1С:Предприятие» и ведения технической документации проекта. СППР может быть использована как в качестве инструмента для проектирования новых информационных систем, разрабатываемых в среде «1С:Предприятия 8», так и для описания и документирования существующих систем, разработанных ранее без использования СППР.
Система проектирования прикладных решений разработана как конфигурация на платформе «1С:Предприятие 8.3».
Подробнее о 1С:СППР можно посмотреть на странице продукта на странице https://v8.1c.ru/tekhnologii/sistema-proektirovaniya-prikladnykh-resheniy/.

Расширение добавляет в 1С:СППР возможности по коммуникациям в команде разработки, которые присутствуют в популярной системе контроля ошибок Bugzilla (https://www.bugzilla.org), 
но отсутствуют в 1С:СППР:
* настраиваемые пользователем почтовые уведомления при изменении статуса ошибки, задачи, идеи или технического проекта;
* групповое обсуждение ошибки, задачи, идеи или технического проекта с просмотром истории обсуждения и уведомлениями по почте.

Описание возможностей:
1. Добавлена возможность просмотра изменений между разными версиями технических проектов, задач, ошибок, идей, элементов справки.
2. Добавлена возможность регистрации списка подписчиков на проекты,технические проекты, задачи, ошибки, идеи. Подписчики добавляются из числа пользователей информационной базы.
3. Добавлена возможность регистрации списка подписчиков на Проекты. Подписчики добавляются из числа пользователей информационной базы. При этом если пользователь является подписчиком проекта, то он является подписчиком «по умолчанию» для всех технических проектов, задач, ошибок, идей проекта.
4. Добавлена возможность оправки по электронной почте уведомлений об изменении технических проектов, задач, ошибок, идей (далее – объект). Уведомления об изменениях отображаться в виде отличий между версиями. Отправка выполняется всем подписчикам объекта, автору и исполнителю(ответственному).
5. Добавлена возможность ведения обсуждений объектов. Для этого к формам объектов добавлена вкладка «Обсуждения», где отображается переписка пользователей, а также можно добавить сообщение. При добавлении сообщения в обсуждение отправляются письма всем подписчикам объекта, автору и исполнителю(ответственному).
6. Добавлена возможность расположения формы списка ошибок, формы списка идей, формы поиска объектов на рабочем столе СППР.

Доработка создана и протестирована на конфигурации СППР версии 2.0.2.12.

Поставляется в виде архива содержащего:
1. Конфигурацию для объединения с новыми объектами метаданных.
2. Расширение с изменениями.
3. Инструкцию по установке и настройке в информационной базе.

Расширение предназначено для 1С:СППР версии 2.0.2.
Для корректной работы расширения необходимо отключить безопасный режим.

См. описание [установки и настройки расширения](/Описание-расширения-1С:СППР-для-отправки-уведомлений/Установка-и-настройка-расширения)

## Внесенные изменения в СППР на скриншотах
![История изменений](https://dev.azure.com/alexeygaidukov/23ca54fb-03e9-4ca1-9a9a-2be8ff94e0fa/_apis/git/repositories/27384b1c-5d0c-4eaa-8e15-83ac9ef2e89e/Items?path=%2F.attachments%2F%D0%98%D1%81%D1%82%D0%BE%D1%80%D0%B8%D1%8F%D0%98%D0%B7%D0%BC%D0%B5%D0%BD%D0%B5%D0%BD%D0%B8%D0%B9-9a9ff6fb-a450-42c0-8825-26c64204bc10.jpg&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)
![Настройки пользователя](https://dev.azure.com/alexeygaidukov/23ca54fb-03e9-4ca1-9a9a-2be8ff94e0fa/_apis/git/repositories/27384b1c-5d0c-4eaa-8e15-83ac9ef2e89e/Items?path=%2F.attachments%2F%D0%9D%D0%B0%D1%81%D1%82%D1%80%D0%BE%D0%B9%D0%BA%D0%B8%D0%9F%D0%BE%D0%BB%D1%8C%D0%B7%D0%BE%D0%B2%D0%B0%D1%82%D0%B5%D0%BB%D1%8F-54490406-70c9-4140-8133-7a911b934d2b.jpg&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)
![Начальная страница](https://dev.azure.com/alexeygaidukov/23ca54fb-03e9-4ca1-9a9a-2be8ff94e0fa/_apis/git/repositories/27384b1c-5d0c-4eaa-8e15-83ac9ef2e89e/Items?path=%2F.attachments%2F%D0%9D%D0%B0%D1%87%D0%B0%D0%BB%D1%8C%D0%BD%D0%B0%D1%8F-73883cfe-6be1-433e-8ec6-0d4359d0eba0.jpg&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)
![Отчет о сравнении версий](https://dev.azure.com/alexeygaidukov/23ca54fb-03e9-4ca1-9a9a-2be8ff94e0fa/_apis/git/repositories/27384b1c-5d0c-4eaa-8e15-83ac9ef2e89e/Items?path=%2F.attachments%2F%D0%9E%D1%82%D1%87%D0%B5%D1%82%D0%9E%D0%A1%D1%80%D0%B0%D0%B2%D0%BD%D0%B5%D0%BD%D0%B8%D0%B8%D0%92%D0%B5%D1%80%D1%81%D0%B8%D0%B9-bbd632c1-fe6b-480c-b7a3-b61e4c27bc81.jpg&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)
![Очередь отправки сообщений](https://dev.azure.com/alexeygaidukov/23ca54fb-03e9-4ca1-9a9a-2be8ff94e0fa/_apis/git/repositories/27384b1c-5d0c-4eaa-8e15-83ac9ef2e89e/Items?path=%2F.attachments%2F%D0%9E%D1%87%D0%B5%D1%80%D0%B5%D0%B4%D1%8C-0629abd0-4813-481b-8230-9b80ee693b73.jpg&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)
![Письмо обсуждения](https://dev.azure.com/alexeygaidukov/23ca54fb-03e9-4ca1-9a9a-2be8ff94e0fa/_apis/git/repositories/27384b1c-5d0c-4eaa-8e15-83ac9ef2e89e/Items?path=%2F.attachments%2F%D0%9F%D0%B8%D1%81%D1%8C%D0%BC%D0%BE%D0%9E%D0%B1%D1%81%D1%83%D0%B6%D0%B4%D0%B5%D0%BD%D0%B8%D1%8F-7421c230-7177-4254-9f2e-a243c6e6820b.jpg&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)
![Письмо о создании](https://dev.azure.com/alexeygaidukov/23ca54fb-03e9-4ca1-9a9a-2be8ff94e0fa/_apis/git/repositories/27384b1c-5d0c-4eaa-8e15-83ac9ef2e89e/Items?path=%2F.attachments%2F%D0%9F%D0%B8%D1%81%D1%8C%D0%BC%D0%BE%D0%A1%D0%BE%D0%B7%D0%B4%D0%B0%D0%BD%D0%B8%D0%B5-30167924-0304-48cd-9e7e-3453f8e25678.jpg&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)
![Письмо о создании версии (изменении)](https://dev.azure.com/alexeygaidukov/23ca54fb-03e9-4ca1-9a9a-2be8ff94e0fa/_apis/git/repositories/27384b1c-5d0c-4eaa-8e15-83ac9ef2e89e/Items?path=%2F.attachments%2F%D0%9F%D0%B8%D1%81%D1%8C%D0%BC%D0%BE%D0%A1%D1%80%D0%B0%D0%B2%D0%BD%D0%B5%D0%BD%D0%B8%D1%8F-6c8f87cc-60ca-4671-9b9b-5345ba44d169.jpg&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)
![Подписчики объекта](https://dev.azure.com/alexeygaidukov/23ca54fb-03e9-4ca1-9a9a-2be8ff94e0fa/_apis/git/repositories/27384b1c-5d0c-4eaa-8e15-83ac9ef2e89e/Items?path=%2F.attachments%2F%D0%9F%D0%BE%D0%B4%D0%BF%D0%B8%D1%81%D1%87%D0%B8%D0%BA%D0%B8%D0%9E%D0%B1%D1%8A%D0%B5%D0%BA%D1%82-7ecedf02-bd1e-4d02-a564-af6c0c7fd5fd.jpg&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)
![Подписчики проекта](https://dev.azure.com/alexeygaidukov/23ca54fb-03e9-4ca1-9a9a-2be8ff94e0fa/_apis/git/repositories/27384b1c-5d0c-4eaa-8e15-83ac9ef2e89e/Items?path=%2F.attachments%2F%D0%9F%D0%BE%D0%B4%D0%BF%D0%B8%D1%81%D1%87%D0%B8%D0%BA%D0%B8%D0%9F%D1%80%D0%BE%D0%B5%D0%BA%D1%82-d6cf2238-dd8c-4cc1-9cec-46dd27fde712.jpg&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)
![Сравнение текстов](https://dev.azure.com/alexeygaidukov/23ca54fb-03e9-4ca1-9a9a-2be8ff94e0fa/_apis/git/repositories/27384b1c-5d0c-4eaa-8e15-83ac9ef2e89e/Items?path=%2F.attachments%2F%D0%A1%D1%80%D0%B0%D0%B2%D0%BD%D0%B5%D0%BD%D0%B8%D0%B5%D0%A2%D0%B5%D0%BA%D1%81%D1%82%D0%BE%D0%B2-306a60d2-49da-4a78-8609-dc1bbd199da7.jpg&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)
![Форма обсуждений](https://dev.azure.com/alexeygaidukov/23ca54fb-03e9-4ca1-9a9a-2be8ff94e0fa/_apis/git/repositories/27384b1c-5d0c-4eaa-8e15-83ac9ef2e89e/Items?path=%2F.attachments%2F%D0%A4%D0%BE%D1%80%D0%BC%D0%B0%D0%9E%D0%B1%D1%81%D1%83%D0%B6%D0%B4%D0%B5%D0%BD%D0%B8%D0%B9-d09f5093-c240-49b3-81b4-a52e1066162c.jpg&download=false&resolveLfs=true&%24format=octetStream&api-version=5.0-preview.1&sanitize=true&versionDescriptor.version=wikiMaster)

