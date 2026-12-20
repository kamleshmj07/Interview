# Pandas & NumPy Interview Notes

See also: [Core_Python_and_OOPs.md](Core_Python_and_OOPs.md), [SQL_Theory_and_Practical.md](../SQL/SQL_Theory_and_Practical.md).

---

## 1. Pandas

### Q: What do you know about pandas?
- An open-source Python library for high-performance data manipulation and analysis.
- The name comes from **"Panel Data"**, i.e. multidimensional data.
- Supports the five major steps of data analysis: load, clean/manipulate, prepare, model, analyse.
- Main structures: `Series` (one column) and `DataFrame` (table).

### Q: How do you combine different DataFrames?

| Method | Use |
|---|---|
| `pd.concat([df1, df2])` | Stack rows (`axis=0`, default) or place side by side (`axis=1`) |
| `df1.merge(df2, on="key", how="inner")` | SQL-style join on **columns** |
| `df1.join(df2)` | Join on the **index** (left join by default) |
| `df1.append(df2)` | Stacked rows. **Removed in pandas 2.0**; use `concat` |

```python
import pandas as pd

emp = pd.DataFrame({"id": [1, 2], "name": ["Asha", "Ravi"]})
sal = pd.DataFrame({"id": [1, 3], "salary": [100, 300]})

print(pd.concat([emp, emp], ignore_index=True).shape)      # (4, 2)
print(emp.merge(sal, on="id", how="left"))                 # Ravi gets NaN
print(emp.set_index("id").join(sal.set_index("id")))       # same join, on the index
```

### Q: `isnull()` vs `isna()`
- They are **identical**: `isnull()` is an alias of `isna()`. Both return `True` for missing values (`NaN`, `None`, `NaT`).
- The opposites are `notna()` / `notnull()`.
- Typical use: `df.isna().sum()` counts missing values per column; then `fillna()` or `dropna()`.

### Q: What is multi-indexing in pandas, and why do we need it?
- A **MultiIndex** has more than one level of row or column labels.
- It represents higher-dimensional data in a 2-D table, and is what `groupby` on several columns returns.
- Select with `.loc[(level1, level2)]` or `.xs()`; flatten with `reset_index()`.
```python
import pandas as pd

df = pd.DataFrame({"year": [2025, 2025, 2026], "city": ["Pune", "Mumbai", "Pune"], "sales": [10, 20, 30]})
m = df.set_index(["year", "city"]).sort_index()

print(m.loc[(2025, "Pune"), "sales"])   # 10
print(m.xs("Pune", level="city"))       # Pune for every year
```

---

## 2. NumPy

### Q: What is broadcasting in NumPy?
- Arithmetic on arrays of **different shapes** without writing loops or copying data.
- Rule: compare shapes from the **right**; two dimensions are compatible if they are equal or one of them is 1.
- It is fast and memory-efficient, because the work happens in C.
```python
import numpy as np

a = np.array([[1, 2, 3], [4, 5, 6]])    # shape (2, 3)
print(a + 10)                           # scalar is stretched to every element
print(a + np.array([10, 20, 30]))       # (3,) is stretched to (2, 3)
print(a + np.array([[100], [200]]))     # (2, 1) is stretched to (2, 3)
```

---

## 3. Data Security

### Q: What is data security? Which algorithms help achieve it?
- Protecting data from unauthorised access, change or loss: **confidentiality, integrity, availability**.

| Need | Algorithms |
|---|---|
| Symmetric encryption (one shared key, data at rest) | AES-256 |
| Asymmetric encryption / key exchange | RSA, elliptic curve (ECDH) |
| Integrity (hashing) | SHA-256, SHA-3; HMAC adds a secret key |
| Password storage | bcrypt, scrypt, Argon2 (never MD5 or SHA-1) |
| Data in transit | TLS |

- Also: access control, masking or tokenising personal data, key rotation, auditing.

---

## 4. Coding Questions

### Q: Find the user with the most securities on each date
*Asked at: Versor (the question text was not recorded; it is inferred from the code in the interview notes)*
```python
import pandas as pd

df = pd.DataFrame([
    {"UserId": 1, "Date": "01-01-2022", "SecurityId": "IBM",   "Units": 100},
    {"UserId": 1, "Date": "01-01-2022", "SecurityId": "GOOGL", "Units": 100},
    {"UserId": 2, "Date": "01-01-2022", "SecurityId": "IBM",   "Units": 300},
    {"UserId": 1, "Date": "01-02-2022", "SecurityId": "AAPL",  "Units": 100},
    {"UserId": 2, "Date": "01-02-2022", "SecurityId": "META",  "Units": 100},
    {"UserId": 2, "Date": "01-02-2022", "SecurityId": "IBM",   "Units": 100},
    {"UserId": 3, "Date": "01-03-2022", "SecurityId": "IBM",   "Units": 100},
    {"UserId": 4, "Date": "01-03-2022", "SecurityId": "GOOGL", "Units": 100},
    {"UserId": 4, "Date": "01-03-2022", "SecurityId": "IBM",   "Units": 100},
])

counts = df.groupby(["Date", "UserId"])["SecurityId"].nunique().reset_index(name="Securities")
top = counts.loc[counts.groupby("Date")["Securities"].idxmax()]
print(top)   # users 1, 2 and 4, with 2 securities each
```
- `idxmax()` returns only one row per date. To keep ties:
  `counts[counts["Securities"] == counts.groupby("Date")["Securities"].transform("max")]`
