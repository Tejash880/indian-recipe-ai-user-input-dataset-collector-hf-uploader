# Feature Request

**Title:** Add Recipe Tags and Categories

**Description:**
This feature adds the ability to assign tags and categories to each recipe in Indic Recipe AI. Tags could include "Vegetarian," "Spicy," "Quick," or regional cuisine types to improve dataset searchability and filtering.

**Motivation:**
Adding tags and categories enhances the dataset’s usefulness for both users and AI models. It allows for better filtering, search, and analysis of recipes by type or dietary preference.

**Proposed Implementation:**
- Add a multi-select input field for tags in the recipe form.
- Add a dropdown or input field for recipe category (e.g., Starter, Main Course, Dessert).
- Save tags and categories in the CSV along with other recipe metadata.
- Update dataset preview to show tags and categories.
- Include new fields in Hugging Face dataset uploads.

**Alternatives Considered:**
- Storing tags in a separate JSON file, but integrating them into the CSV keeps all recipe metadata in one place.

**Additional Context:**
This feature will improve user experience, dataset richness, and AI model training capabilities.
