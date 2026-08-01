# transformer-from-scratch


#### 🌱 Installing dependencies

- Create Python environment
    ```bash
    uv venv
    ```
- Activate environment
    ```bash
    source .venv/bin/activate
    ```
- Install Python libraries
    ```bash
    uv pip install -r pyproject.toml --group dev
    uv pip install -r pyproject.toml --extra test
    ```

### 🌱 Running tests

To run tests (note you need to be in the `tests/` directory):

```bash 
uv run pytest tests/unit_tests.py
```

If you want to run a specific test, e.g. `test_forward`:

```bash
uv run pytest tests/unit_tests.py::test_mlp
```