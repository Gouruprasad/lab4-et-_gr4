# TP 3 — Student Team Report: TDD Relay & CampusPay

**Course:** Engineering Tools — Session 3 (CM3)  
**Institution:** EPITA — School of Engineering and Computer Science  
**Instructor:** Ismail Lachheb  

---

## 👥 Team Information

| Role | Student Full Name | EPITA Login | GitHub Username | Assigned Lead Responsibility |
| :--- | :--- | :--- | :--- | :--- |
| **Student A** | [GOURUPRASAD PARTHIBAN] | `[gouruprasad.parthiban@pita.fr]` | `@[Gouruprasad]` | Cycle 1 Tests (RED) & Cycle 3 Logic (GREEN) |
| **Student B** | [ARLEEN FELICIEN LEO SILVESTER FELICIEN] | `[arleen-felicien.leo-silvester-felicien.epita.fr]` | `@[arleenfelicien22]` | Cycle 2 Tests (RED) & Cycle 1 Logic (GREEN) |
| **Student C** | [FIRSTNAME LASTNAME] | `[login.epita]` | `@[github_username]` | Cycle 3 Tests (RED) & Cycle 2 Logic (GREEN) |

- **Team / Group ID:** `[group 4]`
- **Team GitHub Repository:** `https://github.com/Gouruprasad/lab4-et-_gr4`

---

## Part 1: Scaffolding, PyTest Setup & Fixture Architecture

### 1. PyTest Fixture Lifecycle (`yield` vs `return`)
*Explain why your `empty_repo` fixture in `conftest.py` uses `yield` instead of a plain `return`. Describe what happens before the `yield`, during test execution, and after the `yield`:*

> **Answer:**
> [The empty_repo fixture uses yield instead of return because it allows us to execute teardown code. Before the yield, the fixture instantiates and sets up a fresh WalletRepository. During test execution, the test function receives this repository instance and operates on it. After the test finishes (regardless of whether it passed or failed), the code after the yield runs, calling repo.clear() to wipe the repository. A simple return would only provide the object but would not allow us to clean up the state afterward.]

### 2. State Isolation & Flaky Tests
*Why is state isolation between tests critical? What would happen if `empty_repo` were scoped as `scope="session"` and tests mutated the same dictionary without cleanup?*

> **Answer:**
> [State isolation is critical because tests should be independent and deterministic. If empty_repo were scoped as scope="session", the same repository instance would be shared across all tests in the session. If one test adds a wallet or mutates a balance without cleanup, the next test would start with dirty data. This leads to "flaky tests"—tests that pass or fail depending on the order they are run in. Isolating state ensures every test starts from a known, clean slate.]

---

## Part 2: TDD Cycle 1 — Models, Validation & Parametrization

**Tests Lead (RED):** Student A  
**Logic Implementer (GREEN):** Student B  

### 1. Inventory of Tests Designed for Cycle 1

| Test Function Name | Targeted Function / Class | Assertion Type / Expected Behavior |
| :--- | :--- | :--- |
| `test_wallet_creation_valid` | `Wallet` | Valid attributes initialization |
| `test_wallet_creation_negative_balance_raises` | `Wallet` | `NegativeBalanceError` on negative balance |
| `test_calculate_discount_valid` | `calculate_discount` | Parametrized discount calculations |
| `test_calculate_discount_invalid_profile_raises` | `calculate_discount` | `InvalidProfileError` on unrecognized profile |

### 2. Parametrized Discount Matrix
@pytest.mark.parametrize(
    "amount_cents, profile, expected_discount",
    [
        (1000, "boursier", 200),
        (1555, "boursier", 311),
        (1000, "standard", 0),
        (0, "boursier", 0),
        (0, "standard", 0),
    ],
)
def test_calculate_discount_valid(amount_cents: int, profile: str, expected_discount: int):
    assert calculate_discount(amount_cents, profile) == expected_discount

    ###- **Commit SHA for Failing Tests (RED):** `7354533` — *Commit message: `test(cycle1): add tests for wallet validation and parametrized discounts`*
- **Commit SHA for Passing Logic (GREEN):** `3111ce7` — *Commit message: `feat(cycle1): implement wallet validation and discount calculation`*

## Part 3: TDD Cycle 2 — In-Memory Store & Atomic Transfers

**Tests Lead (RED):** Student B  
**Logic Implementer (GREEN):** Student C  

### 1. Inventory of Tests Designed for Cycle 2

| Test Function Name | Targeted Requirement | Expected Behavior |
| :--- | :--- | :--- |
| `test_add_and_get_wallet` | Storage & Retrieval | Store and retrieve wallet by ID |
| `test_add_duplicate_wallet_raises` | Deduplication | `DuplicateAccountError` on existing ID |
| `test_transfer_success` | Transfer logic | Funds moved accurately between accounts |
| `test_transfer_insufficient_funds_leaves_balances_untouched` | Atomicity guarantee | State unchanged on transfer failure |

### 2. Atomic Transfer Verification
*Paste the code of your test proving that no funds were deducted when a transfer failed:*

```python
def test_transfer_insufficient_funds_leaves_balances_untouched(funded_repo):
    with pytest.raises(InsufficientFundsError):
        funded_repo.transfer("bob.epita", "alice.epita", 9999)

    assert funded_repo.get_wallet("bob.epita").balance_cents == 2000
    assert funded_repo.get_wallet("alice.epita").balance_cents == 5000
```

### 3. Git TDD Evidence
- **Commit SHA for Failing Tests (RED):** N/A — no separate RED commit was reported.
- **Commit SHA for Passing Logic (GREEN):** `b3842f2`

---

## Part 4: TDD Cycle 3 — External Isolation & Mocking with `monkeypatch`

**Tests Lead (RED):** Student C  
**Logic Implementer (GREEN):** Student A  

### 1. Inventory of Tests Designed for Cycle 3

| Test Function Name | Mock Target | Simulating Scenario |
| :--- | :--- | :--- |
| `test_notification_missing_api_key_raises` | `monkeypatch.delenv` | Missing `CAMPUSPAY_API_KEY` |
| `test_notification_success_mocked` | `monkeypatch.setattr` | Fake HTTP 200 without network |
| `test_notification_network_failure_handled` | `monkeypatch.setattr` | `requests.exceptions.ConnectionError` |
| `test_pay_with_discount_success` | Mocked post + funded repo | End-to-end payment with discount |

### 2. Network Isolation Proof
*Explain how your test proves that no real network packets were transmitted during test runs:*

> **Answer:**
> [The test proves no real network packets were transmitted because we used monkeypatch.setattr(requests, "post", fake_post). This temporarily replaces the actual requests.post function in the requests module with our fake function. Therefore, when PaymentService calls requests.post, it executes our local fake function instead of making a real HTTP request to the internet. The real network layer is completely bypassed.]

### 3. Git TDD Evidence
- **Commit SHA for Failing Tests (RED):** N/A — no separate RED commit was reported.
- **Commit SHA for Passing Logic (GREEN):** `d2d2019` — *Commit message: `feat(cycle3): implement resilient PaymentService`*

---

## Part 5: Quality Gate & Coverage Report

Paste the terminal output of:
```bash
uv run pytest --cov=src --cov-branch --cov-report=term-missing
```

```text
uv run pytest --cov=src --cov-branch --cov-report=term-missing
```

- **Final Branch Coverage Percentage:** `____ %`
