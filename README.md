# BambangShop Receiver App
Tutorial and Example for Advanced Programming 2024 - Faculty of Computer Science, Universitas Indonesia

---

## About this Project
In this repository, we have provided you a REST (REpresentational State Transfer) API project using Rocket web framework.

This project consists of four modules:
1.  `controller`: this module contains handler functions used to receive request and send responses.
    In Model-View-Controller (MVC) pattern, this is the Controller part.
2.  `model`: this module contains structs that serve as data containers.
    In MVC pattern, this is the Model part.
3.  `service`: this module contains structs with business logic methods.
    In MVC pattern, this is also the Model part.
4.  `repository`: this module contains structs that serve as databases.
    You can use methods of the struct to get list of objects, or operating an object (create, read, update, delete).

This repository provides a Rocket web framework skeleton that you can work with.

As this is an Observer Design Pattern tutorial repository, you need to implement a feature: `Notification`.
This feature will receive notifications of creation, promotion, and deletion of a product, when this receiver instance is subscribed to a certain product type.
The notification will be sent using HTTP POST request, so you need to make the receiver endpoint in this project.

## API Documentations

You can download the Postman Collection JSON here: https://ristek.link/AdvProgWeek7Postman

After you download the Postman Collection, you can try the endpoints inside "BambangShop Receiver" folder.

Postman is an installable client that you can use to test web endpoints using HTTP request.
You can also make automated functional testing scripts for REST API projects using this client.
You can install Postman via this website: https://www.postman.com/downloads/

## How to Run in Development Environment
1.  Set up environment variables first by creating `.env` file.
    Here is the example of `.env` file:
    ```bash
    ROCKET_PORT=8001
    APP_INSTANCE_ROOT_URL=http://localhost:${ROCKET_PORT}
    APP_PUBLISHER_ROOT_URL=http://localhost:8000
    APP_INSTANCE_NAME=Safira Sudrajat
    ```
    Here are the details of each environment variable:
    | variable                | type   | description                                                     |
    |-------------------------|--------|-----------------------------------------------------------------|
    | ROCKET_PORT             | string | Port number that will be listened by this receiver instance.    |
    | APP_INSTANCE_ROOT_URL   | string | URL address where this receiver instance can be accessed.       |
    | APP_PUUBLISHER_ROOT_URL | string | URL address where the publisher instance can be accessed.       |
    | APP_INSTANCE_NAME       | string | Name of this receiver instance, will be shown on notifications. |
2.  Use `cargo run` to run this app.
    (You might want to use `cargo check` if you only need to verify your work without running the app.)
3.  To simulate multiple instances of BambangShop Receiver (as the tutorial mandates you to do so),
    you can open new terminal, then edit `ROCKET_PORT` in `.env` file, then execute another `cargo run`.

    For example, if you want to run 3 (three) instances of BambangShop Receiver at port `8001`, `8002`, and `8003`, you can do these steps:
    -   Edit `ROCKET_PORT` in `.env` to `8001`, then execute `cargo run`.
    -   Open new terminal, edit `ROCKET_PORT` in `.env` to `8002`, then execute `cargo run`.
    -   Open another new terminal, edit `ROCKET_PORT` in `.env` to `8003`, then execute `cargo run`.

## Mandatory Checklists (Subscriber)
-   [x] Clone https://gitlab.com/ichlaffterlalu/bambangshop-receiver to a new repository.
-   **STAGE 1: Implement models and repositories**
    -   [x] Commit: `Create Notification model struct.`
    -   [x] Commit: `Create SubscriberRequest model struct.`
    -   [x] Commit: `Create Notification database and Notification repository struct skeleton.`
    -   [x] Commit: `Implement add function in Notification repository.`
    -   [x] Commit: `Implement list_all_as_string function in Notification repository.`
    -   [x] Write answers of your learning module's "Reflection Subscriber-1" questions in this README.
-   **STAGE 3: Implement services and controllers**
    -   [x] Commit: `Create Notification service struct skeleton.`
    -   [x] Commit: `Implement subscribe function in Notification service.`
    -   [x] Commit: `Implement subscribe function in Notification controller.`
    -   [x] Commit: `Implement unsubscribe function in Notification service.`
    -   [x] Commit: `Implement unsubscribe function in Notification controller.`
    -   [x] Commit: `Implement receive_notification function in Notification service.`
    -   [x] Commit: `Implement receive function in Notification controller.`
    -   [x] Commit: `Implement list_messages function in Notification service.`
    -   [x] Commit: `Implement list function in Notification controller.`
    -   [x] Write answers of your learning module's "Reflection Subscriber-2" questions in this README.

## Your Reflections
This is the place for you to write reflections:

### Mandatory (Subscriber) Reflections

#### Reflection Subscriber-1
1. `RwLock` is more suitable for this case because it distinguishes between read and write access, which is ideal for a system where notifications are frequently viewed but less often updated. While a `Mutex` provides excellent thread safety, it treats all operations as exclusive, meaning it would block multiple users from reading the list at the same time. By using `RwLock`, we can take advantage of concurrent read access, allowing the program to handle multiple notification requests simultaneously while still ensuring that only one thread can safely perform a write operation.
2. Rust does not allow direct mutation of static variables like Java because it prioritizes memory safety and prevents data races at compile time. Allowing unrestricted mutation of global variables could lead to unsafe concurrent access in multi-threaded programs. Therefore, Rust requires synchronization primitives like `RwLock` or `Mutex` to safely control access. The `lazy_static` crate is used to initialize complex static variables at runtime while still maintaining thread safety.

#### Reflection Subscriber-2
1. Yes, I explored parts outside the tutorial steps, especially `src/lib.rs`. From this file, I learned how `lazy_static` is used to create global instances like `REQWEST_CLIENT` and `APP_CONFIG` that can be safely accessed across the application. I also understood how `AppConfig` manages configuration using environment variables and default values, making the application more flexible. Additionally, I learned how error handling is standardized using custom `Result` and `ErrorResponse`, ensuring consistent API responses. Overall, this gave me a better understanding of how Rocket-based application are structured.
2. The Observer pattern makes adding new subscribers incredibly easy because the Publisher and Receivers are loosely coupled. We can seamlessly plug in more Receiver instances simply by registering their URLs via the subscribe endpoint, without needing to alter the Main app's codebase. However, spawning multiple instances of the Main app would not be as straightforward with our current implementation. Since we currently rely on an in-memory database (`DashMap`), each Main app instance would hold an isolated, unsynchronized list of subscribers. To support multiple Main apps effectively, we would need to upgrade our architecture by replacing the in-memory storage with a centralized external database so all instances share the same data.
3. Yes, I have tried adding tests and enhancing documentation in Postman, where I wrote simple test scripts to verify response status codes and expected response body fields, which helped catch issues without manually inspecting every response. Writing documentation was also useful for noting down the expected request format and purpose of each endpoint, making it easier to revisit later. These features are especially beneficial in a Group Project where multiple people share the same Postman collection, as they reduce miscommunication about API behavior.
