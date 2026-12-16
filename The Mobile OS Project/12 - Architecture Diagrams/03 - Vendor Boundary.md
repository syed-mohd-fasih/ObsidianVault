# Vendor Boundary

Current mobile pattern:

```text
+-----------------------+
| Generic Android       |
+-----------------------+
| Stable interfaces     |
+-----------------------+
| Vendor implementation |
|                       |
| custom driver         |
| custom firmware      |
| custom hardware       |
+-----------------------+
```

Desired long-term modular pattern:

```text
+-----------------------------+
| Android / Linux / other OS |
+-----------------------------+
| Standard module contract   |
+-----------------------------+
| Vendor implementation      |
|                             |
| whatever the vendor wants  |
+-----------------------------+
| Standard physical interface |
+-----------------------------+
| Hardware module             |
+-----------------------------+
```

The vendor retains implementation freedom.

The interoperability boundary becomes the constrained part.
