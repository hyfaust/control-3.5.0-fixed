# Octave Control Package - Octave 9.x Compatibility Fix

## Problem Description

Running `pkg install -forge control` on Octave 9.4.0 fails with compilation errors:

```
lti_input_idx.cc:96:5: error: 'Range' was not declared in this scope
   96 |     Range mat_idx (1, idx-offset);
lti_input_idx.cc:97:10: error: expected ';' before 'opt_idx'
   97 |     Range opt_idx (idx+1-offset, len);
```

Additional compilation errors during build:

```
sl_ab08nd.cc:139:33: error: passing 'const Matrix' as 'this' argument discards qualifiers
  139 |     a.fortran_vec (), lda,

sl_ab08nd.cc:201:28: error: 'xpow' was not declared in this scope
  201 |     gain = c * xpow (a, double (n-1-nu)).matrix_value() * b;
```

## Root Cause Analysis

### Breaking Changes in Octave 9 C++ API

Control package 3.5.0 was written for Octave 7/8. Octave 9 introduced breaking changes to its underlying C++ API in three main areas:

---

### 1. `Range` Class Removed

|          | Octave ≤ 8                  | Octave 9                              |
| -------- | --------------------------- | ------------------------------------- |
| Type     | Global `Range` class        | `octave::range<T>` template class     |
| Header   | `<Range.h>` (implicit)      | `<octave/Range.h>`                    |
| Constructor | `Range(a, b)`            | `octave::range<double>(a, 1, b)`      |

Octave 9 replaced the standalone `Range` class with the template `octave::range<T>`. The old uppercase `Range` no longer exists. Only a forward declaration is retained in `ov-legacy-range.h` for legacy file format compatibility, but no full implementation is provided.

**Affected file**: `src/lti_input_idx.cc`

---

### 2. `Matrix::fortran_vec()` Requires Non-const Object

|          | Octave ≤ 8                     | Octave 9                        |
| -------- | ------------------------------ | ------------------------------- |
| Method signature | `T* fortran_vec() const` | `T* fortran_vec()` (non-const) |

Octave 9 tightened the const qualifier on `fortran_vec()`, requiring the calling object itself to be non-const. The control package extensively uses `const Matrix x = args(n).matrix_value()` followed by `x.fortran_vec()`, which fails to compile under Octave 9.

**Affected files**: `src/sl_ab08nd.cc` and many others

---

### 3. `xpow` Function Moved to `octave` Namespace

|          | Octave ≤ 8            | Octave 9              |
| -------- | --------------------- | --------------------- |
| Function location | Global namespace `xpow()` | `octave::xpow()`  |
| Header   | `<xpow.h>`            | `<octave/xpow.h>`     |

Octave 9 moved the `xpow` series of functions into the `octave` namespace to avoid naming conflicts.

**Affected files**: `src/sl_ab08nd.cc`, `src/sl_ag08bd.cc`, `src/sl_tg04bx.cc`

---

## Fix Details

### Fix 1: `Range` → `Matrix` Manual Construction

**File**: `src/lti_input_idx.cc`

**Original code**:

```cpp
Range mat_idx (1, idx-offset);
Range opt_idx (idx+1-offset, len);
retval(2) = offset;
retval(1) = opt_idx;
retval(0) = mat_idx;
```

**Fixed code**:

```cpp
// Octave 9 compatibility: Range -> Matrix
octave_idx_type mat_len = idx - offset;
octave_idx_type opt_len = len - (idx + 1 - offset);
Matrix mat_idx (dim_vector (1, mat_len > 0 ? mat_len : 0));
Matrix opt_idx (dim_vector (1, opt_len > 0 ? opt_len : 0));
for (octave_idx_type i = 0; i < mat_len; i++)
  mat_idx(i) = i + 1;
for (octave_idx_type i = 0; i < opt_len; i++)
  opt_idx(i) = idx + 1 - offset + i;
retval(2) = offset;
retval(1) = opt_idx;
retval(0) = mat_idx;
```

**Explanation**: `Range(1, n)` essentially generates a row vector `[1, 2, ..., n]`. Since `Range` is no longer directly assignable as an `octave_value` in Octave 9, we use `Matrix` to manually construct an equivalent row vector with identical content.

---

### Fix 2: Remove `const` Qualifier

**Affected files**: All `.cc` files using `fortran_vec()`

**Original code**:

```cpp
const Matrix a = args(0).matrix_value ();
// ...
a.fortran_vec (), lda,  // Compilation error: discards qualifiers
```

**Fixed code**:

```cpp
Matrix a = args(0).matrix_value ();  // Removed const
// ...
a.fortran_vec (), lda,  // OK
```

**Explanation**: `fortran_vec()` is no longer a const method in Octave 9, so the object calling it must be non-const. This change does not affect functionality—the variable is only used in local function scope, and removing const has no side effects.

**Files involved**:

- `sl_ab08nd.cc`
- `sl_ag08bd.cc`
- `sl_tg04bx.cc`
- And all other files declaring `Matrix` and calling `fortran_vec()`

---

### Fix 3: `xpow` Namespace Correction

**Affected files**: `sl_ab08nd.cc`, `sl_ag08bd.cc`, `sl_tg04bx.cc`

**Original code**:

```cpp
#include <xpow.h>
// ...
gain = c * xpow (a, double (n-1-nu)).matrix_value() * b;
```

**Fixed code**:

```cpp
#include <octave/xpow.h>
// ...
gain = c * octave::xpow (a, double (n-1-nu)).matrix_value() * b;
```

**Explanation**: Octave 9 moved `xpow` into the `octave` namespace, and the header file path is now `<octave/xpow.h>`.

---

### Fix 4: Makefile Parallel Build Race Condition

**File**: `src/Makefile`

**Original code**:

```makefile
mkdir sltmp
```

**Fixed code**:

```makefile
mkdir -p sltmp
```

**Explanation**: `mkdir sltmp` returns a non-zero exit code when the directory already exists, causing make to abort. Changed to `mkdir -p` to silently succeed if the directory exists.

---

## Fix Results

| Item               | Status                                                                             |
| ------------------ | ---------------------------------------------------------------------------------- |
| Compilation        | ✅ Success                                                                          |
| Basic functionality | ✅ `ss()`, `tf()`, `step()`, etc. work correctly                                   |
| Warnings           | LTO type mismatch warnings present (legacy Fortran/C interface issue, no functional impact) |

Successful compilation output example:

```
For information about changes from previous versions of the control package, run 'news control'.
```


