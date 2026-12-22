---
name: flutter-architecture-best-practices
description: "Design, implement, or review feature-first Flutter apps using MVVM, Riverpod, repositories, services, and Freezed domain models. Use when scaffolding a Flutter feature, deciding where logic belongs, wiring dependencies, or refactoring Flutter architecture."
---

# Flutter Architecture Best Practices

Use feature-first folders, MVVM for presentation, Riverpod for state management and dependency wiring, and Freezed for domain models. Start with the simplest structure that meets the feature's needs.

## Feature layout

```text
lib/
  app/                         # Bootstrap, routing, app-wide wiring
  features/
    catalog/
      presentation/            # Views, ViewModels, UI state
      data/                    # Services, source models, repository implementations
      domain/
        models/                # Freezed domain models
        repositories/          # Repository interfaces
        use_cases/             # Only when needed
```

Create directories as needed and keep feature-specific code in its owning feature. Inspect existing conventions before editing. Apply these boundaries to the feature in scope and reuse existing providers, clients, and models where they fit.

## Layer boundaries

- **Views** render state and forward user intent. Keep widget-specific layout, animations, focus, and simple navigation in the View. Keep business rules and data fetching out of widgets.
- **ViewModels** expose immutable UI state and handle user actions. They consume repository interfaces or use cases, convert outcomes into presentation state, and keep `BuildContext` out of state logic.
- **Services** wrap an external source such as an API, database, or platform plugin. Validate and decode external inputs into typed source models at the boundary. Return typed results and keep application state and data policy out of services.
- **Repositories** are the source of truth for the application data they own. Implement domain-facing interfaces, consume services, and map source models to Freezed domain models. Keep source-specific serialization in `data/`. Add caching, retry, or offline synchronization only when required and keep those policies in the repository.
- **Use cases** coordinate complex business workflows or logic reused across ViewModels. Depend on repository interfaces. Skip pass-through use cases. Domain models and interfaces can live in `domain/` even when there are no use cases.

User actions flow from the View to the ViewModel and then to the repository, optionally through a use case. State flows back to the View through the ViewModel's provider. Keep repository implementations and services out of presentation imports; wire concrete dependencies through providers.

## Riverpod and immutable state

1. Provide services, repositories, and use cases through Riverpod. Construct them with explicit constructor dependencies and keep those classes independent of Riverpod. Expose the repository interface through its provider so tests and alternate environments can replace it.
2. Use `Notifier` for synchronous initialization and `AsyncNotifier` when initialization loads data asynchronously. Declare reactive dependencies with `ref.watch` in the ViewModel's `build` method. Use `AsyncValue` for asynchronous loading, data, and errors where it fits. Give an action its own status when it must preserve already displayed data, such as when saving or refreshing.
3. Use `ConsumerWidget` or `ConsumerStatefulWidget`. Render from `ref.watch`; use `ref.read(provider.notifier)` in callbacks to invoke ViewModel methods. Use `ref.listen` for one-off UI reactions such as showing a snackbar. Keep side effects out of widget builds.
4. Automatically dispose screen-scoped providers unless state must outlive the screen. Clean up owned subscriptions and cancel in-flight work where supported. When requests can overlap, define which result wins so stale completions cannot overwrite current state.
5. Use Freezed for domain models and consider it for UI state when value equality, `copyWith`, or explicit state variants help. Replace snapshots rather than mutating published data. Follow the project's existing code generation workflow and Riverpod declaration style.

## Architecture scale

| Level | Apply when | What to add |
| --- | --- | --- |
| Foundation | A feature needs UI and data access | MVVM, immutable state, Riverpod wiring, and repositories and services for external data. |
| Business workflows | Logic is complex, reused, or coordinates repositories | Focused use cases with tests for the workflow. |
| Offline and sync | Product requirements specify offline or synchronization behavior | Explicit freshness, retry, and conflict policies with tests for recovery. |

Choose per feature. Offline support does not require a use-case layer.

## Reference feature: catalog

`CatalogApiService` validates the response and returns `ProductDto` values. `CatalogRepositoryImpl` maps them to Freezed `Product` models and implements `CatalogRepository`. The repository provider exposes that interface. `CatalogViewModel` watches the repository provider and exposes the catalog through an `AsyncNotifier`. `CatalogScreen` watches its state, renders loading, empty, error, or data views, and forwards retry to the ViewModel.

When implementing or reviewing a feature:

- Check that the View never directly calls a repository, service, or plugin and that API models stay in the data layer.
- Unit-test source decoding, repository mapping and failure handling, and any use-case rules that apply. Test ViewModel state transitions with a fake repository override in a `ProviderContainer`.
- Widget-test rendering and interactions with overrides in a `ProviderScope`. Cover loading, success, failure, and retry where applicable.
- Run the project's code generator when annotated declarations change, then run `flutter analyze` and the relevant `flutter test` targets.

## References

- [Flutter architecture recommendations](https://docs.flutter.dev/app-architecture/recommendations)
- [Riverpod documentation](https://riverpod.dev/)
- [Freezed package](https://pub.dev/packages/freezed)
