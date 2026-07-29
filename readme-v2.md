# ray-hc/blm_network_analysis — Review (v2)

## Status
The project appears to be in an **active research prototype** stage. The presence of a detailed `README.md` outlining complex, multi-step analysis workflows, the use of structured data loading utilities (`utils/data_analysis/*`), and the inclusion of a `Makefile` suggests significant development effort. However, the reliance on Jupyter Notebooks for core logic execution (as noted in the README) and the explicit warning about non-deterministic algorithms indicate that the code is not yet production-ready or fully hardened for reproducibility outside of the original author's environment.

## Features
*   **Data Collection Pipeline:** Provides scripts (`utils/data_collection/*`) and a `Makefile` to systematically download various datasets from Twitter (tweets, users, friends, etc.).
*   **Geospatial Data Processing:** Contains utilities (`utils/common/geo_helpers.py`) to process raw Twitter geo-objects into usable formats like GeoJSON polygons and calculate user centroids based on multiple geotags.
*   **Network Graph Construction:** Implements logic to load and generate edge lists (`utils/data_analysis/load_edges.py`), representing follower relationships, distinguishing between general and geotagged edges.
*   **User Profile Aggregation:** Utilities exist to process raw user data from SQLite into structured Pandas DataFrames, calculating metrics like location counts and identifying geotagged users (`utils/data_analysis/load_users.py`).
*   **Comparative Modeling:** The analysis framework supports comparing observed adoption rates against theoretical models (simple contagion, complex contagion, broadcast model) using simulation notebooks (`4_simulations.ipynb`).

## Limitations
*   **Execution Flow Dependency:** The README explicitly states that the four Jupyter Notebooks *must* be run in order, creating a brittle dependency chain for analysis execution.
*   **Data Persistence/State Management:** The system relies heavily on saving intermediate results to Feather files (`.ftr`) and SQLite databases (`.sqlite`), but there is no centralized mechanism shown for managing which data sources are up-to-date or if the entire pipeline needs re-running from scratch.
*   **API Dependency Risk:** The README highlights a critical dependency risk: Twitter's deprecation of the Academic API, making future data collection difficult.
*   **Incomplete Utility Functions:** Several utility files (e.g., `utils/data_analysis/load_places.py`) are truncated or incomplete in the provided context, suggesting unfinished components.

## Bugs & Risks
*   **Type Coercion Risk in Edge Generation:** In `utils/data_analysis/load_edges.py`, when generating `edges_df`, the code explicitly casts 'Source' and 'Target' to string (`astype(str)`). If subsequent analysis expects integer IDs, this will cause silent type mismatches or errors downstream.
*   **SQLiteDict Context Management:** In `utils/data_analysis/load_users.py` and `utils/data_analysis/load_edges.py`, the use of `with SqliteDict(...) as u_dict:` is good, but the manual calling of `.close(force=True)` after iteration in `generate_users_dfs()` might mask underlying resource management issues if the context manager isn't fully handling cleanup across all paths.
*   **Hardcoded Paths/Imports:** The file `utils/common/user.py` contains an import that references a non-existent relative path (`from utils.common.user import User, Place`), which points to itself or is redundant given the existence of `utils/common/user.py`. This suggests potential circular dependency confusion or outdated code structure.
*   **Lack of Input Validation:** The data loading scripts assume that necessary files (e.g., `.ftr` files) exist or can be regenerated perfectly. There is no robust error handling for missing *input* datasets required to run the analysis notebooks.

## Suggested Cleanups
*   **Implement Unit Tests:** Add unit tests, especially around `utils/common/geo_helpers.py`, to validate geometric calculations (e.g., `geo_contains_geo`) using known inputs rather than relying solely on integration testing via notebooks.
*   **Refactor Notebook Logic:** Convert the core logic from the Jupyter Notebooks into modular Python functions within a dedicated analysis module, allowing them to be called programmatically and tested independently of the notebook environment.
*   **Dependency Hygiene in `common/user.py`:** Remove or correct the redundant import statement: `from utils.common.user import User, Place`.
*   **Centralize Constants Usage:** Review `utils/common/constants.py` to ensure that all file paths are consistently constructed using `pathlib.Path` objects throughout, rather than mixing string formatting with path operations.

## Summary
This repository provides a comprehensive, multi-stage framework for analyzing social network contagion related to #BlackLivesMatter, spanning data collection through complex simulation modeling. The structure is highly detailed but relies heavily on sequential execution across notebooks and intermediate file states. Significant effort should be directed toward modularizing the analysis logic and implementing robust testing to ensure reproducibility beyond the original author's setup.

---
*Generated by repo-reviewer using Ollama model `gemma4:latest` on 2026-07-29.*
