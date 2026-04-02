# GlobalBudget Pattern

Drop-in template for Python scripts that make multiple HTTP/subprocess calls
and risk being killed by an external timeout (cron SIGTERM, systemd, etc.).

## The Pattern

```python
import time

class GlobalBudget:
    """Track wall-clock budget across an entire run.

    Usage:
        budget = GlobalBudget(total_seconds=480)
        if budget.exceeded(): return []           # skip expensive step
        timeout = budget.clamp(15)               # cap single call
    """

    MARGIN = 5.0  # seconds reserved for teardown / file writes

    def __init__(self, total_seconds: float):
        self._total = total_seconds
        self._start = time.time()

    def elapsed(self) -> float:
        return time.time() - self._start

    def remaining(self) -> float:
        return max(0.0, self._total - self.elapsed())

    def exceeded(self) -> bool:
        return self.remaining() <= self.MARGIN

    def clamp(self, requested: float) -> float:
        """Return min(requested, remaining - MARGIN), at least 1s."""
        available = self.remaining() - self.MARGIN
        return max(1.0, min(requested, available))
```

## Integration Checklist

1. **Add to top-level entry point:**
   ```python
   budget = GlobalBudget(total_seconds=480)  # ~80% of cron timeout
   ```

2. **Guard each HTTP call:**
   ```python
   def http_get(url, timeout=8, budget=None):
       if budget and budget.exceeded(): return None
       t = budget.clamp(timeout) if budget else timeout
       # ... urlopen(req, timeout=t)
   ```

3. **Guard each subprocess call:**
   ```python
   if budget and budget.exceeded(): return []
   t = budget.clamp(20) if budget else 20
   subprocess.run([...], timeout=t)
   ```

4. **Guard loops:**
   ```python
   for item in items:
       if budget.exceeded():
           print("⏰ Budget exhausted, stopping early")
           break
       process(item, budget=budget)
   ```

5. **Log budget on exit:**
   ```python
   print(f"Budget used: {budget.elapsed():.1f}s / {budget_seconds}s")
   ```

## Sizing the Budget

| Cron timeout | Recommended budget_seconds |
|---|---|
| 300s (5 min) | 240s |
| 600s (10 min) | 480s |
| 1800s (30 min) | 1500s |

Rule of thumb: set budget to **80% of cron timeout** to leave room for
final I/O and delivery.

## Per-Call Timeout Sizing

With `N` topics and `K` HTTP calls per topic:

```
max safe per-call timeout = budget_seconds / (N × K) × 0.5
```

Example: 9 topics × 4 calls = 36 calls, budget 480s → `480/36*0.5 ≈ 6.7s`
→ set default timeout to `8s` (slightly generous, budget.clamp() catches overruns).
