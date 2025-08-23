# Refactoring Merge Request

**Title:** Refactor Recipe Form and Dataset Handling

**Description:**
This merge request refactors the recipe form code and dataset handling logic in Indic Recipe AI to improve readability, maintainability, and performance.

**Changes Made:**
- Reorganized recipe form code into smaller, reusable functions
- Improved image saving logic with consistent hashed filenames
- Optimized CSV reading and writing to reduce redundant file operations
- Added comments and docstrings for all major functions
- Enhanced caching for dataset preview and Hugging Face upload

**Motivation:**
Refactoring improves code clarity, reduces technical debt, and ensures that future features can be added more easily.

**Testing Steps:**
1. Run the app locally using `streamlit run app.py`
2. Add, edit, and save recipes to verify proper CSV handling
3. Upload dataset to Hugging Face to ensure files are uploaded correctly
4. Verify all forms and previews work as expected

**Additional Notes:**
No functional changes are made; this MR focuses on code structure and maintainability.
