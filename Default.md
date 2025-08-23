# Default Merge Request Template

**Title:** Update Recipe Upload and Dataset Management Features

**Description:**
This merge request improves the recipe upload form, adds better validation for ingredients and instructions, and enhances the dataset management features in Indic Recipe AI.

**Related Issues:**
- Issue #12 (Enhance recipe validation)
- Issue #15 (Improve dataset preview and filtering)

**Changes Made:**
- Updated recipe form with stricter validation rules
- Added total_time_minutes calculation automatically
- Improved image saving with hashed filenames
- Enhanced dataset preview with language filters
- Updated Hugging Face upload to handle images efficiently

**Testing Steps:**
1. Run the app locally using `streamlit run app.py`
2. Add a new recipe and upload an image
3. Check that the recipe is saved in `recipes.csv` correctly
4. Preview dataset and apply language filters
5. Upload dataset to Hugging Face and verify files

**Additional Notes:**
This MR ensures better data integrity and smoother integration with Hugging Face Hub.
