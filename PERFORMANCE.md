# Performance Optimization Report

## Baseline Measurements

#### Commit duration = Render duration + Layout effects. In all our cases layouteffects don't contribute to our metrics

### Interaction A: Sort countries

- **Commit duration**: 184 ms
- **Render duration**: 184 ms
- **Screenshot**: ![screenshot](screenshots/baseline/sort-countries.png)

### Interaction B: Search countries

- **Commit duration**: 190 ms
- **Render duration**: 190 ms
- **Screenshot**: ![screenshot](screenshots/baseline/search-countries.png)

### Interaction C: Change year

- **Commit duration**: 203.6 ms
- **Render duration**: 203.6 ms
- **Screenshot**: ![screenshot](screenshots/baseline/change-year.png)

### Interaction D: Toggle column

- **Commit duration**: 185.6 ms
- **Render duration**: 185.6 ms
- **Screenshot**: ![screenshot](screenshots/baseline/toggle-column.png)

## Optimized Measurements

### Interaction A: Sort countries

- **Commit duration**: 13.3 ms
- **Render duration**: 13.3 ms
- **Screenshot**: ![screenshot](screenshots/optimized/sort-countries.png)

### Interaction B: Search countries

- **Commit duration**: 13.9 ms
- **Render duration**: 13.9 ms
- **Screenshot**: ![screenshot](screenshots/optimized/search-countries.png)

### Interaction C: Change year

- **Commit duration**: 35 ms
- **Render duration**: 35 ms
- **Screenshot**: ![screenshot](screenshots/optimized/change-year.png)

### Interaction D: Toggle column

- **Commit duration**: 23 ms
- **Render duration**: 23 ms
- **Screenshot**: ![screenshot](screenshots/optimized/toggle-column.png)

## Summary of Improvements

| Interaction      | Baseline (ms) | Optimized (ms) | Improvement |
| ---------------- | ------------- | -------------- | ----------- |
| Sort countries   | 184           | 13.3           | 1380 %      |
| Search countries | 190           | 13.9           | 1367 %      |
| Change year      | 203.6         | 35             | 580 %       |
| Toggle column    | 185           | 20.3           | 911 %       |
| **Average**      | **190**       | **20.6**       | **1059 %**  |
