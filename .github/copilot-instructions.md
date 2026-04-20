# Workflow

The environment variable `DEPS_IMAGE` contains the Docker image with all dependencies pre-installed.
**All project code and tests MUST run inside this container:**

```bash
docker run --rm -v "$(pwd):/repo" -w /repo "$DEPS_IMAGE" python3 -m pytest tests/tests_tqdm.py::test_disabled_repr tests/tests_tqdm.py::test_disabled_reset tests/tests_tqdm.py::test_disabled_unpause tests/tests_tqdm.py::test_format_meter tests/tests_tqdm.py::test_postfix tests/tests_tqdm.py::test_repr -xvs
```

Do NOT `pip install` on the host — the container already has everything.
Make sure all tests passed after making changes.
