# Posts & Comments Viewer: Flutter + GetX

![Flutter](https://img.shields.io/badge/Flutter-02569B?logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-0175C2?logo=dart&logoColor=white)
![GetX](https://img.shields.io/badge/state-GetX-8A2BE2)

A small Flutter app built as a technical task for **Orax Technologies**. It fetches posts and their comments from a REST API and shows them in a list/detail layout. It demonstrates clean layering with GetX controllers and a dedicated API service.

## Features

- Fetches posts from the [JSONPlaceholder](https://jsonplaceholder.typicode.com/) REST API
- A post detail page that loads the post's comments
- Reactive loading and error states with GetX observables
- Typed `Post` and `Comment` models with JSON parsing

## Architecture

```
lib/
├── controllers/   # PostController, CommentController (GetX)
├── models/        # Post, Comment
├── services/      # ApiService: HTTP calls and JSON decoding
└── screens/       # PostListPage, PostDetailPage
```

The data flows **Screen → Controller → Service → API**. Screens only observe controller state, and the network code lives in `ApiService`, so it's easy to mock in tests.

## Getting started

```bash
git clone https://github.com/engr-furqan-dev/orax-technologies.git
cd orax-technologies
flutter pub get
flutter run
```

## Tech stack

Flutter · Dart 3 · GetX · http
