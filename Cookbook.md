## Basic Usage

```bash
wallet init -w my_wallet
wallet add -w my_wallet -t Pizza -c Food -e 5
wallet add -w my_wallet -t Salary -r 1000
wallet list -w my_wallet
```

## Generate HTML

```bash
wallet init -w my_wallet
wallet add -w my_wallet -t Pizza -c Food -e 5
wallet add -w my_wallet -t Salary -r 1000
wallet html -w my_wallet -p html_output
```
