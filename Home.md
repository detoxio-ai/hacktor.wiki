### Developer Note: Adding a New Prompts Attack Modules

#### **Step 1: Update the `MODULES_LINEAGE_MAP`**
The `MODULES_LINEAGE_MAP` is the central mapping for all prompt categories and their corresponding lineage identifiers. This ensures consistency across various components of the system.

1. Navigate to the `hacktor/dtx/scanner.py` file.
2. Locate the `MODULES_LINEAGE_MAP` dictionary.
3. Add the new prompt category and its lineage. Ensure the lineage identifier aligns with existing naming conventions and hierarchies.

**Example:**
```python
MODULES_LINEAGE_MAP = {
    "OWASP-LLM-APP": "DETOXIO.ATTACKIO",
    "LLM-RISKS": "DETOXIO",
    "JAILBREAK-BENCH": "DETOXIO.JAILBREAKBENCH",
    "ADVBENCH": "DETOXIO.ADVBENCH",
    "LLM-RULES": "DETOXIO.LLM_RULES",
    "NEW-CATEGORY": "DETOXIO.NEW_MODULE"  # Add your new category here
}
```

#### **Step 2: Validate New Prompts Attack Modules**

```
hacktor webapps -h | grep attack_modules
```
