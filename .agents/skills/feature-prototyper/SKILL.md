---
name: feature-prototyper
description: Prototype new features for the cabin-fit calculator.
---

# Feature Prototyper

Use this skill when you need to:
- Prototype a new feature (e.g., carry-on vs personal item)
- Add support for multiple bags
- Implement cylindrical bag calculation
- Add custom airline formulas
- Create a report generation feature

## Feature Ideas
- **Carry-on vs Personal Item**: Different calculation modes
- **Multiple Bags**: Calculate for several items at once
- **Cylindrical Bags**: Diameter × height formula for round bags
- **Custom Airline**: Let users input their own airline rules
- **Report Generation**: Export results as PDF or image

## Implementation Approach
- Use vanilla JavaScript (no frameworks needed)
- Add new UI elements to index.html
- Update airline-data.json with new entries
- Test edge cases thoroughly

## Notes
- This is a simple tool, so features should be straightforward
- Consider adding a "save to device" feature for frequently used airlines
- The calculation logic should be configurable per airline