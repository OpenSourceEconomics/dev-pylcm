## dev-pylcm Pixi workspace

This directory contains a Pixi-based workspace that ties together the following
projects:

- [`dags`](https://github.com/OpenSourceEconomics/dags)
- [`pylcm`](https://github.com/OpenSourceEconomics/pylcm)
- [`lcm-paper`](https://github.com/OpenSourceEconomics/lcm-paper)

The workspace is configured via `pyproject.toml` and uses Pixi for environment
management.

### Clone all repositories (SSH, copy-paste)

Run the following in an empty directory where you want to keep the workspace (for
example, this `dev-pylcm` directory):

```bash
git clone git@github.com:OpenSourceEconomics/dags.git
git clone git@github.com:OpenSourceEconomics/pylcm.git
git clone git@github.com:OpenSourceEconomics/lcm-paper.git
```

After cloning, your layout should look like:

```text
dev-pylcm/
  pyproject.toml
  README.md
  dags/
  pylcm/
  lcm-paper/
```

### Using Pixi

1. **Install the environment**

   ```bash
   pixi install
   ```

1. **Use the workspace**

   For example, to start a Python REPL inside the Pixi environment:

   ```bash
   pixi run python
   ```

   Or to run a one-off check that the main packages import correctly (after cloning
   them):

   ```bash
   pixi run python -c "import dags, lcm"
   ```

### Running Tests

```bash
pixi run -e py314 tests           # Run all tests
pixi run -e py314 tests-dags      # Run dags tests only
pixi run -e py314 tests-pylcm     # Run pylcm tests only
```

### Type Checking

```bash
pixi run -e ty ty
```
