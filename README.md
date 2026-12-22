# AWS Infrastructure Manager

A desktop (PyQt5) and command-line tool for managing EC2, S3, IAM and Lambda resources.

**Status: closed.** No further work is planned. This is the latest of three related projects, after `AutomatedEC2Management` and `aws_infra_manager`.

## What is here

- `main.py`: entry point
- `aws_infra_gui_v2.py`: desktop interface
- `scripts/`: managers for EC2, S3, IAM and Lambda
- `plugins/`: example plugin

## Before you use it

It was not run for this summary and has no tests. It acts on a **real AWS account**: it can create, change and delete resources and incur charges. Use a sandbox account with limited permissions.

## Running it

```bash
pip install -r requirements.txt
python main.py --help
```

## License

[MIT + NO CLAUDE (MITNC-1.0)](LICENSE). It excludes Anthropic, PBC, so it is not an OSI-approved open source license.
