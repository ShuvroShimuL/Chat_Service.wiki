# Coding Standards (Python)

## Variable Names:
* Format: Variables should be named in lowercase with underscores between words (**_Snake Case_**).
* Boolean Variables: Use prefixes like is_, has_, and have_ when naming Booleans to indicate predicates.
* Examples:
* price_of_fakibaji_in_nsu
* is_student = True
* has_access = False

## Constants Names:
* Definition: Constants are typically defined at the module level.
* Format: Constants should be in ALL CAPS with underscores separating words.
* Examples:
* MAX_OVERFLOW
* TOTAL_ITEMS

## Method Names:
* Format: Methods should also be in lowercase with underscores between words (**_Snake Case_**).
* Example:
* def calculate_total(): print("Calculates total")

## Package and Module Names:
* Format: Names should be short and lowercase. If multiple words are necessary, underscores should be used (**_Snake Case_**).
* Examples:
* utilities
* data_processing

## Class Names:
* Format: Use **_PascalCase_** (or CapWords) for class names.
* Example:
* class ShoppingCart def init(self, items): self.items = items

## Exception Names:
* Convention: Since exceptions are classes, use the **_PascalCase_** format. Include the suffix "Error" if the exception class represents an error.
* Example:
* class DatabaseError(Exception): pass

## Indentation:
* Standard: Use 4 spaces per level of indentation.
* Example:
* if is_valid and has_permission: process_data()