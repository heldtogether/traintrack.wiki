# 📦 Semantic Versioning for Datasets

We suggest you version datasets using the format:

    MAJOR.MINOR.PATCH
    

* * *

🔺 MAJOR — Breaking Changes
---------------------------

Bump the **MAJOR** version when changes **break compatibility** with previous versions:

*   Schema changes (e.g., removed or renamed columns, changed data types)
    
*   Key identifiers change meaning (e.g., `user_id` now references something different)
    
*   Assumptions or invariants are no longer valid (e.g., value ranges or formats change)
    
*   Data is removed or restructured in a way that breaks downstream processing
    

> **Example**:  
> `1.0.0 → 2.0.0` if a column is dropped or renamed

* * *

🔼 MINOR — Additive, Backward-Compatible Changes
------------------------------------------------

Bump the **MINOR** version when you **add new data or features** without breaking existing functionality:

*   New columns or fields added
    
*   New rows or records added (assuming they don’t violate assumptions)
    
*   Supplemental or derived data added
    
*   Metadata enhancements
    

> **Example**:  
> `1.2.0 → 1.3.0` if you add a new `country_code` column

* * *

🛠 PATCH — Fixes and Safe Tweaks
--------------------------------

Bump the **PATCH** version when you make **backward-compatible bug fixes or tweaks**:

*   Correcting typos or data errors
    
*   Fixing values in existing fields
    
*   Reordering rows (without changing semantics)
    
*   Minor formatting or metadata updates
    

> **Example**:  
> `1.2.3 → 1.2.4` if you correct misspelled names


* * *

🧬 Example Version History
--------------------------

Version | Description
-- | --
1.0.0 | Initial release with columns: id, name, age
1.1.0 | Added column: email
1.1.1 | Fixed typos in name field
2.0.0 | Renamed id → user_id (breaking change)
