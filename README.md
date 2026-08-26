# Poetry Practice

A small practice project for learning Poetry as a dependency management
and packaging tool for Python projects.

## About

This repository is a practical exercise based on real dependencies
from my Django backend project.

Instead of creating a fictional dependency list, I used the actual
dependencies from the project and migrated them from
`requirements.txt`, `requirements-dev.txt`, and `requirements-test.txt`
to Poetry.

## What I Practiced

- creating a project with `poetry new`
- adding and removing dependencies with `poetry add` and `poetry remove`
- managing dependency groups
- creating and inspecting virtual environments
- checking the dependency tree with `poetry show --tree`
- generating and updating `poetry.lock`
- validating the project with `poetry check`
- running commands with `poetry run`
- configuring Poetry with `poetry config`
- managing Python versions with `poetry env use`
- inspecting project environments with `poetry env info`

## Poetry Files

### `pyproject.toml`

Contains the project's metadata and direct dependencies.

### `poetry.lock`

Contains the resolved versions of the project's dependencies,
including transitive dependencies.

## Dependency Migration

The original dependencies were split into:

- main dependencies
- development dependencies
- test/load-testing dependencies

Only direct dependencies were declared explicitly.
Transitive dependencies are resolved and managed by Poetry.

## Purpose

The goal of this repository is to practice the basic Poetry workflow
and understand how it differs from managing dependencies with pip and
`requirements.txt`.