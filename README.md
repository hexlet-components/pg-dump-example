<div align="center">

<a href="https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=pg-dump-example">
    <picture>
        <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_white_rus.svg">
        <img src="https://raw.githubusercontent.com/Hexlet/brand-assets/master/images/svg/hexlet_wordmark_primary_rus.svg" alt="Хекслет" height="64">
    </picture>
</a>

# pg-dump-example

[![CI](https://github.com/hexlet-components/pg-dump-example/actions/workflows/nodeci.yml/badge.svg)](https://github.com/hexlet-components/pg-dump-example/actions/workflows/nodeci.yml)
[![Check](https://github.com/hexlet-components/pg-dump-example/actions/workflows/check.yml/badge.svg)](https://github.com/hexlet-components/pg-dump-example/actions/workflows/check.yml)

</div>

Проект создаёт и поддерживает команда [Хекслета](https://hexlet.io/?utm_source=github&utm_medium=link&utm_campaign=pg-dump-example), образовательного проекта.

## Зачем это нужно

База с реальными данными для курсов по SQL: пользователи, курсы, заказы, сотрудники, а также схемы под разбор нормализации (1NF, 2NF, 3NF).

Нужна, чтобы писать запросы к чему-то осмысленному, а не к таблице из трёх строк. Разворачивается одной командой локально или в докере.

## Requirements

- Installed PostgreSQL and Git
- Created database with name `hexlet`
- Created role with name of your system user ([roles and grant permissions in PostgreSQL](https://www.digitalocean.com/community/tutorials/how-to-use-roles-and-manage-grant-permissions-in-postgresql-on-a-vps-2))

## Install

```bash
git clone https://github.com/hexlet-components/pg-dump-example.git
cd pg-dump-example
# load schema and insert data
make # see Makefile for details
```
