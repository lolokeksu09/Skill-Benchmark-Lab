# Skill-Benchmark-Lab — карта репозитория

Лаборатория воспроизводимых сравнений инженерных навыков. Карта охватывает основные точки входа ветки `main`.

## Где искать по задаче

| Задача | С чего начать |
|---|---|
| Условия эксперимента | [README.md](benchmarks/project-workflow-standard/README.md) → [PLAN.md](benchmarks/project-workflow-standard/PLAN.md) → [manifests/](benchmarks/project-workflow-standard/manifests) |
| Подготовка и оценка | [setup.py](benchmarks/project-workflow-standard/setup.py) → [evaluate.py](benchmarks/project-workflow-standard/evaluate.py) → [verify.py](benchmarks/project-workflow-standard/verify.py) |
| Запуски и результаты | [runs/](benchmarks/project-workflow-standard/runs) → [results/](benchmarks/project-workflow-standard/results) → [project-workflow-standard.yml](.github/workflows/project-workflow-standard.yml) |

## Дерево ключевых файлов

- [.github/workflows/](.github/workflows)
  - [project-workflow-standard.yml](.github/workflows/project-workflow-standard.yml)
- [benchmarks/project-workflow-standard/](benchmarks/project-workflow-standard)
  - [evaluate.py](benchmarks/project-workflow-standard/evaluate.py)
  - [manifests/](benchmarks/project-workflow-standard/manifests)
  - [PLAN.md](benchmarks/project-workflow-standard/PLAN.md)
  - [README.md](benchmarks/project-workflow-standard/README.md)
  - [results/](benchmarks/project-workflow-standard/results)
  - [runs/](benchmarks/project-workflow-standard/runs)
  - [setup.py](benchmarks/project-workflow-standard/setup.py)
  - [verify.py](benchmarks/project-workflow-standard/verify.py)
- [README.md](README.md)

## Как продолжить работу

Чтобы посмотреть остальные отслеживаемые файлы выбранной части проекта, выполните из корня:

```sh
git ls-files -- benchmarks/project-workflow-standard
```

Структура сверена с коммитом `c2379e82245b`. При продолжении в другой ревизии проверьте, какие пути добавились, исчезли или переехали:

```sh
git diff --name-status --diff-filter=ADR -M c2379e82245b HEAD
```

При переносе указанного файла или появлении нового основного модуля обновите его маршрут в этой карте вместе с изменением.
