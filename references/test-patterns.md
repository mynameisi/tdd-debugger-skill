# Test Patterns Reference

Common `unittest` + `unittest.mock` patterns for TDD debugging.

## Table of Contents
1. [Timeout / Budget guard](#1-timeout--budget-guard)
2. [Mock HTTP calls](#2-mock-http-calls)
3. [Mock subprocess](#3-mock-subprocess)
4. [Mock file I/O](#4-mock-file-io)
5. [Signature tests (contract testing)](#5-signature-tests-contract-testing)
6. [Timing tests](#6-timing-tests)

---

## 1. Timeout / Budget guard

Test that a class tracks elapsed time and gates expensive calls:

```python
import time, unittest
from my_module import GlobalBudget

class TestGlobalBudget(unittest.TestCase):

    def test_not_exceeded_when_fresh(self):
        b = GlobalBudget(total_seconds=60)
        self.assertFalse(b.exceeded())

    def test_exceeded_after_sleep(self):
        b = GlobalBudget(total_seconds=0.05)
        time.sleep(0.1)
        self.assertTrue(b.exceeded())

    def test_clamp_limits_timeout(self):
        b = GlobalBudget(total_seconds=10)
        time.sleep(0.05)
        self.assertLess(b.clamp(30), 30)
        self.assertGreater(b.clamp(30), 0)

    def test_function_returns_none_when_budget_exceeded(self):
        from my_module import http_get
        b = GlobalBudget(total_seconds=0.01)
        time.sleep(0.05)
        self.assertIsNone(http_get("https://example.com", budget=b))
```

---

## 2. Mock HTTP calls

```python
from unittest.mock import patch

@patch("my_module.http_get", return_value=None)
def test_handles_network_failure(self, mock_get):
    result = my_function()
    self.assertEqual(result, [])

@patch("my_module.http_get", return_value='{"items": []}')
def test_parses_empty_response(self, mock_get):
    result = search_github("test")
    self.assertEqual(result, [])
```

---

## 3. Mock subprocess

```python
from unittest.mock import patch, MagicMock

@patch("my_module.subprocess.run")
def test_skips_subprocess_on_bad_exit(self, mock_run):
    mock_run.return_value = MagicMock(returncode=1, stdout="", stderr="error")
    result = search_x_via_scraper("query")
    self.assertEqual(result, [])

@patch("my_module.subprocess.run")
def test_parses_subprocess_json_output(self, mock_run):
    mock_run.return_value = MagicMock(
        returncode=0,
        stdout='{"content": "some result text about the topic"}',
        stderr=""
    )
    result = search_x_via_scraper("query")
    self.assertIsInstance(result, list)
```

---

## 4. Mock file I/O

```python
from unittest.mock import patch, mock_open

@patch("builtins.open", mock_open(read_data='{"topics": []}'))
def test_loads_topics_file(self):
    data = load_json("/fake/path.json")
    self.assertIn("topics", data)

# For json.load specifically:
@patch("my_module.load_json", return_value={"topics": []})
def test_generate_report_with_empty_topics(self, mock_load):
    path, content = generate_report(slot_label="test")
    self.assertIn("报告", content)
```

---

## 5. Signature tests (contract testing)

Use these to define the API before implementing it (pure RED-phase tests):

```python
import inspect, unittest
import my_module

class TestApiContracts(unittest.TestCase):

    def test_http_get_accepts_budget_param(self):
        sig = inspect.signature(my_module.http_get)
        self.assertIn("budget", sig.parameters)

    def test_generate_report_accepts_budget_seconds(self):
        sig = inspect.signature(my_module.generate_report)
        self.assertIn("budget_seconds", sig.parameters)

    def test_class_exists(self):
        self.assertTrue(hasattr(my_module, "GlobalBudget"))
```

---

## 6. Timing tests

Verify a mocked pipeline completes quickly — catches accidentally unmocked slow calls:

```python
import time

@patch("my_module.http_get", return_value=None)
@patch("my_module.subprocess.run", return_value=MagicMock(returncode=1))
def test_pipeline_fast_with_mocks(self, *_):
    start = time.time()
    result = run_pipeline()
    self.assertLess(time.time() - start, 2.0, "Pipeline too slow — check for unmocked I/O")
```
