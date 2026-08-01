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
cd tests
uv run pytest unit_tests.py::test_mlp
```

If you want to run a specific test, e.g. `test_forward`:

```bash
pytest test_student.py::test_forward
```