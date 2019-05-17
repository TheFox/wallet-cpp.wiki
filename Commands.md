## Usage

```bash
$ wallet <command> [options]
```

## Common options

- `--verbose`: (optional) Verbose log output.
- `--wallet <path>`: (optional) Path to the wallet repository.
- `--title <string>`: Used for Entry title or Epic title.
- `--date <string>`: (optional) Set or filter by Date. (Format: YYYY-MM-DD)
- `--category <string>`: (optional) Set or filter by Category.
- `--epic <string>`: (optional) Set or filter by Epic handle.

## Init command

Initializes a new wallet. Every other command will also initialize a new wallet repository if a path to a non-existing directory is provided. Default path is `~/.wallet`.

```bash
$ wallet init [options]
```

Example

```bash
$ wallet init -w /path/to/wallet
```

## Add command

```bash
$ wallet add [options]
```

Options

- `--id <string>`: (optional) When an ID is provided WalletCpp will look-up if the ID already exists in the database. Also see `--force` option.
- `--date <string>`: (optional) Set a date. (Format: YYYY-MM-DD, default: today)
- `--title <string>` (required)
- `--revenue <number>` (optional)
- `--expense <number>` (optional)
- `--category <string>`: (optional) Set a category. (Default: `default`)
- `--epic <string>`: (optional) Set an Epic handle. If no Epic with this handle exist a new one will be created. (Default: `default`)
- `--comment <string>` (optional)
- `--interactive`: (optional) Add entry interactively.
- `--force`: (optional) This will add the entry even if `--id` is provided and already exists in the database.
- `--no-force`: (optional) Opposite of `--force`.

Example: add a new entry with 100 (EUR) revenue.

```bash
$ wallet add -w /path/to/wallet -t My_Title -r 100
```

Example: add a new entry with 50 (EUR) expense. (Expenses must be without minus sign.)

```bash
$ wallet add -t 'My expense' -e 50
```

Example: add a new entry with a category. (Default category is `default`.)

```bash
$ wallet add -t 'My expense' -e 50 -c Food
```

## List Command

```bash
$ wallet list [options]
```

Options

- `--date <string>`: (optional) Filter by Date. (Format: YYYY-MM-DD, default: show all)
- `--category <string>`: (optional) Filter by Category. (Default: show all)

Example: list only Food entries.

```bash
$ wallet list -c Food
```

Example: list only entries from November 2018.

```bash
$ wallet list -d 2018-11
```

## HTML Command

```bash
$ wallet html [options]
```

Options

- `--verbose`: (optional) Verbose log output.
- `--path <string>`: (optional) Output directory path. (Default: `<wallet>/html`)

Example: create HTML files inside the wallet repository. Will be `/path/to/wallet/html`.

```bash
$ wallet html -w /path/to/wallet
```

Example: create HTML files in a different directory.

```bash
$ wallet html -w /path/to/wallet -p /path/to/html
```

## Epic Command

```bash
$ wallet epic [options]
```

Options

- `--handle <string>` (required)
- `--title <string>` (optional)
- `--bgcolor <string>` (optional)
- `--remove`: For removing an epic by handle.

Example: Add a new Epic or update an existing one.

```bash
$ wallet epic --handle epic1 --title 'My Epic1'
```

Example: Remove an Epic by handle.

```bash
$ wallet epic --handle epic1 --remove
```
