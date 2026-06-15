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

- **Commit duration**: 185.6 s
- **Render duration**: 185.6 ms
- **Screenshot**: ![screenshot](screenshots/baseline/toggle-column.png)

## Optimized Measurements

### Interaction A: Sort countries

- **Commit duration**: \_\_\_ s
- **Render duration**: \_\_\_ ms
- **Screenshot**: ![screenshot](screenshots/optimized/sort-countries.png)

### Interaction B: Search countries

- **Commit duration**: \_\_\_ s
- **Render duration**: \_\_\_ ms
- **Screenshot**: ![screenshot](screenshots/optimized/search-countries.png)

### Interaction C: Change year

- **Commit duration**: \_\_\_ s
- **Render duration**: \_\_\_ ms
- **Screenshot**: ![screenshot](screenshots/optimized/change-year.png)

### Interaction D: Toggle column

- **Commit duration**: \_\_\_ s
- **Render duration**: \_\_\_ ms
- **Screenshot**: ![screenshot](screenshots/optimized/toggle-column.png)

## Summary of Improvements

| Interaction      | Baseline (ms) | Optimized (ms) | Improvement |
| ---------------- | ------------- | -------------- | ----------- |
| Sort countries   | \_\_\_        | \_\_\_         | \_\_\_%     |
| Search countries | \_\_\_        | \_\_\_         | \_\_\_%     |
| Change year      | \_\_\_        | \_\_\_         | \_\_\_%     |
| Toggle column    | \_\_\_        | \_\_\_         | \_\_\_%     |
| **Average**      | **\_\_\_**    | **\_\_\_**     | **\_\_\_%** |
