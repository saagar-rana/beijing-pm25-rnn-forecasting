# src

Reusable Python modules go here: functions more than one notebook needs, such as data loading, windowing, metrics and plotting helpers.

To import from a notebook in `notebooks/`:

```python
import sys
sys.path.append("..")
from src.my_module import my_function
```
