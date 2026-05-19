# pydantic-ai-pandas

This project is included in [pydantic-ai-toolbox](https://github.com/wachawo/pydantic-ai-toolbox/blob/main/docs/PANDAS.md).

## Install

```bash
pip install "pydantic-ai-toolbox[pandas]"
```

## Usage

```python
import pandas as pd
from pydantic_ai import Agent
from pydantic_ai_toolbox import PandasToolset

pd_kit = PandasToolset(
    dataframes={"orders": pd.read_csv("orders.csv")},
    max_preview_rows=100,
    max_query_rows=1_000,
)

agent = Agent("openai:gpt-4o", toolsets=[pd_kit])
agent.run_sync("How many rows in 'orders' have price greater than 20?")
```

Full reference and a runnable example: [PANDAS.md](https://github.com/wachawo/pydantic-ai-toolbox/blob/main/docs/PANDAS.md).
