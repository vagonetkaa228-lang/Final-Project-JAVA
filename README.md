```text
PendulumCalculator/
├── .mvn/                      # Maven wrapper (локальная версия Maven)
├── src/                       # Исходный код
│   ├── main/
│   │   └── java/
│   │       ├── finalproject/  # Основной пакет приложения
│   │       │   ├── app/       # Запуск приложения (MainApp)
│   │       │   ├── exception/ # Кастомные исключения (BodyNotFound, InvalidPhysicsState)
│   │       │   ├── model/     # Модели данных (Pendulum, Planet, Moon, CelestialBody, SolarSystemBody)
│   │       │   └── service/   # Бизнес-логика (PendulumService, FileService)
│   │       └── org/example/   # Дополнительный пакет (App)
│   └── test/                  # Юнит-тесты (JUnit)
├── target/                    # Скомпилированные файлы (добавлен в .gitignore)
├── .gitignore                 # Список игнорируемых файлов для Git
├── pom.xml                    # Конфигурация сборки Maven и зависимости
└── saved_pendulums.json       # Файл данных (сохраненные состояния маятников)
