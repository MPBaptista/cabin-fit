---
name: airline-data-manager
description: Manage and update airline cabin bag dimension data in the data file.
---

# Airline Data Manager

Use this skill when you need to:
- Add a new airline to the dimension data
- Update existing airline limits
- Remove obsolete airlines
- Validate data integrity
- Generate data summaries

## Airline Data Location
The airline dimension data lives in `airline-data.json` in the project root.

## Data Structure
The JSON file contains airline entries with:
- Airline name/code
- Cabin bag dimension limits (L, W, H in cm)
- Calculation method (sum of dimensions, diameter × height, etc.)
- Special notes or exceptions

## Common Operations

### Adding a new airline
```bash
# The data file is structured as an array of airline objects
# Each object has: name, code, limits (l, w, h), formula, notes
```

### Checking data validity
- All dimensions should be positive
- Limits should be in centimeters
- Formula should be one of: `sum`, `diameter_height`, or custom
- Some airlines use inch-based limits that need conversion

### Updating limits
- Verify the airline's official policy before updating
- Check for seasonal changes or special events
- Note any exceptions (e.g., "extra baggage fees for oversized")

## Testing
Run the test suite:
```bash
npm test
```

## Notes
- The data file is typically a simple JSON array
- Some airlines have different formulas for cylindrical vs rectangular bags
- Keep a backup of the original data when making changes
- The data should be kept relatively up-to-date as airline policies change