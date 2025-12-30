# Calendar Generator - Single-File HTML/JavaScript Architecture

## Executive Summary

This document specifies the architecture for [`calendar-gen.html`](../calendar-gen.html), a self-contained single-file HTML/JavaScript application that generates 6 calendar variants matching the functionality of the existing Python scripts. The application will be browser-based, print-optimized, and require no server-side processing.

---

## 1. File Structure

The single HTML file will be organized into clearly delineated sections:

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <meta name="viewport" content="width=device-width, initial-scale=1.0">
    <title>Calendar Generator</title>
    
    <!-- SECTION 1: EXTERNAL DEPENDENCIES -->
    <script src="https://cdn.jsdelivr.net/npm/date-holidays@3.23.0/dist/index.min.js"></script>
    
    <!-- SECTION 2: SCREEN CSS (UI Controls) -->
    <style id="screen-styles">
        /* Control panel styling */
        /* Form elements */
        /* Layout for controls */
    </style>
    
    <!-- SECTION 3: PRINT CSS (Calendar Styles) -->
    <style id="print-styles">
        /* Base calendar styles */
        /* Calendar-type-specific styles */
        /* @media print rules */
    </style>
</head>
<body>
    <!-- SECTION 4: UI CONTROLS -->
    <div id="control-panel" class="no-print">
        <!-- Form controls -->
    </div>
    
    <!-- SECTION 5: CALENDAR CONTAINER -->
    <div id="calendar-container">
        <!-- Generated calendar HTML inserted here -->
    </div>
    
    <!-- SECTION 6: JAVASCRIPT -->
    <script>
        // 6.1 Configuration & Constants
        // 6.2 Utility Functions
        // 6.3 Holiday Integration
        // 6.4 Base Calendar Generator Class
        // 6.5 Calendar Type Implementations
        // 6.6 UI Controller
        // 6.7 Initialization
    </script>
</body>
</html>
```

---

## 2. JavaScript Architecture

### 2.1 Class Hierarchy

```
CalendarGenerator (Abstract Base Class)
├── DailyCalendar
├── DailyByMonthMultiitemCalendar
├── WeeklyCalendar
├── WeeklyMultiitemCalendar
├── MonthlyMultiitemCalendar
└── MultiyearCalendar
```

### 2.2 Core Classes

#### **CalendarGenerator (Base Class)**

```javascript
class CalendarGenerator {
    constructor(year, country, holidays) {
        this.year = year;
        this.country = country;
        this.holidays = holidays;
        this.locale = navigator.language || 'en-US';
    }
    
    // Abstract method - must be implemented by subclasses
    generate() {
        throw new Error('generate() must be implemented by subclass');
    }
    
    // Shared utility methods
    isHoliday(date) { /* ... */ }
    getDayType(date) { /* returns 'day', 'saturday', 'sunday', or 'holiday' */ }
    getMonthName(month, format = 'long') { /* uses Intl.DateTimeFormat */ }
    getDayName(dayOfWeek, format = 'short') { /* uses Intl.DateTimeFormat */ }
    formatDate(date) { /* ... */ }
}
```

#### **Calendar Type Implementations**

Each calendar type extends `CalendarGenerator` and implements its own `generate()` method:

```javascript
class DailyCalendar extends CalendarGenerator {
    generate() {
        // Returns HTML string for year-at-a-glance daily tracker
        // Layout: 12 rows (months) × 31 columns (days)
        // Orientation: Landscape
    }
}

class DailyByMonthMultiitemCalendar extends CalendarGenerator {
    constructor(year, country, holidays, taskCells = 10) {
        super(year, country, holidays);
        this.taskCells = taskCells;
    }
    
    generate() {
        // Returns HTML string with 12 separate month tables
        // Each month: day rows with 10 task columns + notes column
        // Orientation: Portrait
        // Includes page breaks between months
    }
}

class WeeklyCalendar extends CalendarGenerator {
    generate() {
        // Returns HTML string for weekly single-task tracker
        // Uses ISO week numbers
        // Groups weeks by month
        // Orientation: Landscape
    }
}

class WeeklyMultiitemCalendar extends CalendarGenerator {
    constructor(year, country, holidays, taskCells = 12) {
        super(year, country, holidays);
        this.taskCells = taskCells;
    }
    
    generate() {
        // Returns HTML string for weekly multi-task tracker
        // 12 task columns per week
        // Vertical month labels (writing-mode: sideways-lr)
        // Orientation: Portrait
    }
}

class MonthlyMultiitemCalendar extends CalendarGenerator {
    constructor(year, country, holidays, taskRows = 38) {
        super(year, country, holidays);
        this.taskRows = taskRows;
    }
    
    generate() {
        // Returns HTML string with 38 task rows × 12 month columns
        // Orientation: Portrait
    }
}

class MultiyearCalendar extends CalendarGenerator {
    constructor(startYear, country, holidays, taskRows = 31) {
        super(startYear, country, holidays);
        this.yearRange = 10;
        this.taskRows = taskRows;
    }
    
    generate() {
        // Returns HTML string with 31 task rows × 10 year columns
        // Orientation: Landscape
    }
}
```

### 2.3 Utility Functions Module

```javascript
const CalendarUtils = {
    // ISO week calculations
    getISOWeek(date) {
        // Returns [year, week, dayOfWeek] tuple
    },
    
    getFirstMondayOfYear(year) {
        // Returns first Monday in ISO week year
    },
    
    // Date range utilities
    getDaysInMonth(year, month) { /* ... */ },
    getMonthRange(year, month) { /* returns [firstDayOfWeek, daysInMonth] */ },
    
    // Locale utilities
    getMonthNames(locale, format = 'long') {
        // Returns array of 12 month names
    },
    
    getDayNames(locale, format = 'short') {
        // Returns array of 7 day names
    },
    
    // HTML generation helpers
    escapeHtml(text) { /* ... */ },
    createTableCell(content, className, attributes = {}) { /* ... */ }
};
```

### 2.4 Holiday Integration Module

```javascript
const HolidayManager = {
    holidaysInstance: null,
    
    initialize(country) {
        // Initialize date-holidays library
        this.holidaysInstance = new Holidays(country);
    },
    
    isHoliday(date) {
        if (!this.holidaysInstance) return false;
        const holidays = this.holidaysInstance.isHoliday(date);
        return holidays && holidays.length > 0;
    },
    
    getHolidayName(date) {
        if (!this.holidaysInstance) return null;
        const holidays = this.holidaysInstance.isHoliday(date);
        return holidays && holidays.length > 0 ? holidays[0].name : null;
    },
    
    getSupportedCountries() {
        // Returns list of country codes supported by date-holidays
        return Holidays.getCountries();
    }
};
```

### 2.5 UI Controller

```javascript
const UIController = {
    elements: {
        calendarType: null,
        yearInput: null,
        countrySelect: null,
        generateButton: null,
        calendarContainer: null
    },
    
    init() {
        // Cache DOM elements
        // Attach event listeners
        // Load saved preferences from localStorage
        // Set default values
        // Auto-detect browser locale
    },
    
    loadPreferences() {
        const country = localStorage.getItem('calendar-country');
        const calendarType = localStorage.getItem('calendar-type');
        // Apply saved preferences or defaults
    },
    
    savePreferences() {
        localStorage.setItem('calendar-country', this.elements.countrySelect.value);
        localStorage.setItem('calendar-type', this.elements.calendarType.value);
    },
    
    detectBrowserCountry() {
        // Extract country from navigator.language (e.g., 'en-US' -> 'US')
        const locale = navigator.language || 'en-US';
        const parts = locale.split('-');
        return parts.length > 1 ? parts[1] : 'US';
    },
    
    generateCalendar() {
        // Get form values
        // Validate inputs
        // Initialize HolidayManager
        // Instantiate appropriate calendar generator
        // Generate HTML
        // Update calendar container
        // Apply calendar-specific CSS class
        // Save preferences
    },
    
    populateCountrySelect() {
        // Populate dropdown with supported countries
        // Sort alphabetically
        // Set default based on browser locale or localStorage
    }
};
```

---

## 3. UI Design

### 3.1 Control Panel Layout

```
┌─────────────────────────────────────────────────────────┐
│  Calendar Generator                                      │
│  ─────────────────────────────────────────────────────  │
│                                                          │
│  Calendar Type: [Dropdown ▼]  Year: [2025]             │
│  Country: [Dropdown ▼]         [Generate Calendar]      │
│                                                          │
└─────────────────────────────────────────────────────────┘
```

### 3.2 Control Panel HTML Structure

```html
<div id="control-panel" class="no-print">
    <h1>Calendar Generator</h1>
    <form id="calendar-form">
        <div class="form-row">
            <div class="form-group">
                <label for="calendar-type">Calendar Type:</label>
                <select id="calendar-type" name="calendar-type">
                    <option value="daily">Daily (Year-at-a-glance)</option>
                    <option value="daily_by_month_multiitem" selected>
                        Daily by Month (Multi-task)
                    </option>
                    <option value="weekly">Weekly (Single-task)</option>
                    <option value="weekly_multiitem">Weekly (Multi-task)</option>
                    <option value="monthly_multiitem">Monthly (Multi-task)</option>
                    <option value="multiyear">Multi-year (10 years)</option>
                </select>
            </div>
            
            <div class="form-group">
                <label for="year">Year:</label>
                <input type="number" id="year" name="year" 
                       min="1900" max="2100" value="2025">
            </div>
        </div>
        
        <div class="form-row">
            <div class="form-group">
                <label for="country">Country:</label>
                <select id="country" name="country">
                    <!-- Populated dynamically -->
                </select>
            </div>
            
            <div class="form-group">
                <button type="button" id="generate-btn">
                    Generate Calendar
                </button>
            </div>
        </div>
    </form>
</div>
```

### 3.3 Control Panel CSS

```css
#control-panel {
    max-width: 800px;
    margin: 20px auto;
    padding: 20px;
    background: #f5f5f5;
    border-radius: 8px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.1);
}

#control-panel h1 {
    margin: 0 0 20px 0;
    font-size: 24px;
    color: #333;
}

.form-row {
    display: flex;
    gap: 20px;
    margin-bottom: 15px;
}

.form-group {
    flex: 1;
    display: flex;
    flex-direction: column;
}

.form-group label {
    margin-bottom: 5px;
    font-weight: bold;
    color: #555;
}

.form-group select,
.form-group input {
    padding: 8px;
    border: 1px solid #ccc;
    border-radius: 4px;
    font-size: 14px;
}

#generate-btn {
    padding: 10px 20px;
    background: #007bff;
    color: white;
    border: none;
    border-radius: 4px;
    cursor: pointer;
    font-size: 14px;
    font-weight: bold;
    align-self: flex-end;
}

#generate-btn:hover {
    background: #0056b3;
}

@media print {
    .no-print {
        display: none !important;
    }
}
```

---

## 4. Library Selection

### 4.1 Recommended Library: `date-holidays`

**CDN Link:**
```html
<script src="https://cdn.jsdelivr.net/npm/date-holidays@3.23.0/dist/index.min.js"></script>
```

**Justification:**

1. **Comprehensive Coverage**: Supports 100+ countries with official public holidays
2. **Active Maintenance**: Regularly updated with new holidays and corrections
3. **CDN Availability**: Available via jsDelivr and unpkg CDNs
4. **Browser Compatible**: Works in all modern browsers without transpilation
5. **Simple API**: Easy to use with minimal configuration
6. **No Dependencies**: Standalone library with no external dependencies
7. **Lightweight**: ~50KB minified, acceptable for single-file application
8. **Feature Match**: Provides same functionality as Python `holidays` library

**Alternative Considered:**
- **`holidays-js`**: Less comprehensive country coverage
- **`moment-holiday`**: Requires Moment.js dependency (deprecated)
- **Custom implementation**: Would require maintaining holiday data manually

### 4.2 Usage Pattern

```javascript
// Initialize for specific country
const holidays = new Holidays('US');

// Check if date is holiday
const date = new Date(2025, 0, 1); // January 1, 2025
const isHoliday = holidays.isHoliday(date);

// Get holiday name
if (isHoliday) {
    console.log(isHoliday[0].name); // "New Year's Day"
}

// Get all holidays for year
const allHolidays = holidays.getHolidays(2025);
```

---

## 5. Print Support Strategy

### 5.1 CSS Architecture

The print CSS will be organized into three layers:

1. **Base Print Styles**: Common to all calendar types
2. **Calendar-Type-Specific Styles**: Applied via body class
3. **Media Print Rules**: Hide UI, adjust layout

### 5.2 Base Print Styles

```css
/* Common calendar styles */
body {
    font-family: "sans-serif";
    margin: 0;
    padding: 0;
}

table {
    border-spacing: 0;
    border-collapse: collapse;
    width: 100%;
}

td {
    border: 1px solid black;
}

/* Day type styling */
.saturday-cell, .sunday-cell, .holiday-cell {
    background-color: #c0c0c0;
}

.holiday-digit {
    color: red;
}

.sunday-digit {
    color: red;
    font-weight: bold;
}

/* Page break support */
.pagebreak {
    page-break-after: always;
}
```

### 5.3 Calendar-Type-Specific Styles

Applied via body class (e.g., `<body class="calendar-daily">`):

```css
/* Daily Calendar - Landscape */
body.calendar-daily {
    /* Landscape-specific styles */
}

body.calendar-daily td.month-cell {
    width: 3.8%;
    border: 0px;
}

body.calendar-daily td.day-cell {
    width: 2.6%;
    height: 2em;
}

/* Daily by Month - Portrait */
body.calendar-daily-by-month-multiitem {
    /* Portrait-specific styles */
}

/* Weekly - Landscape */
body.calendar-weekly {
    /* Landscape-specific styles */
}

body.calendar-weekly td.week-cell {
    width: 19%;
    height: 2em;
}

/* Weekly Multiitem - Portrait */
body.calendar-weekly-multiitem {
    /* Portrait-specific styles */
}

body.calendar-weekly-multiitem td.month-cell {
    writing-mode: sideways-lr;
    text-align: center;
    width: 1em;
}

/* Monthly Multiitem - Portrait */
body.calendar-monthly-multiitem {
    /* Portrait-specific styles */
}

/* Multiyear - Landscape */
body.calendar-multiyear {
    /* Landscape-specific styles */
}
```

### 5.4 Media Print Rules

```css
@media print {
    /* Hide UI controls */
    .no-print {
        display: none !important;
    }
    
    /* Remove margins for full-page printing */
    @page {
        margin: 2cm;
    }
    
    /* Landscape orientation for specific calendar types */
    body.calendar-daily,
    body.calendar-weekly,
    body.calendar-multiyear {
        /* Browser will respect page-break-before if needed */
    }
    
    /* Portrait orientation for specific calendar types */
    body.calendar-daily-by-month-multiitem,
    body.calendar-weekly-multiitem,
    body.calendar-monthly-multiitem {
        /* Browser will respect page-break-before if needed */
    }
    
    /* Ensure page breaks work */
    .pagebreak {
        page-break-after: always;
        page-break-inside: avoid;
    }
    
    /* Prevent table rows from breaking across pages */
    tr {
        page-break-inside: avoid;
    }
    
    /* Ensure colors print correctly */
    * {
        -webkit-print-color-adjust: exact;
        print-color-adjust: exact;
    }
}
```

### 5.5 Print Orientation Handling

**Note**: CSS cannot directly control print orientation. Users must select orientation in the browser's print dialog:

- **Landscape**: Daily, Weekly, Multiyear
- **Portrait**: Daily by Month, Weekly Multiitem, Monthly Multiitem

The application should include a visual indicator or instruction text (hidden on print) to guide users.

---

## 6. Implementation Strategy

### 6.1 Implementation Order

**Phase 1: Foundation (Build Core Infrastructure)**
1. Create HTML file structure with sections
2. Implement `CalendarUtils` utility functions
3. Implement `HolidayManager` integration
4. Create `CalendarGenerator` base class
5. Implement `UIController` skeleton

**Phase 2: Calendar Generators (Implement One at a Time)**
6. Implement `DailyByMonthMultiitemCalendar` (default, most complex)
7. Implement `DailyCalendar` (simplest, good for testing)
8. Implement `WeeklyCalendar` (introduces ISO week logic)
9. Implement `WeeklyMultiitemCalendar` (builds on weekly)
10. Implement `MonthlyMultiitemCalendar` (simple grid)
11. Implement `MultiyearCalendar` (similar to monthly)

**Phase 3: UI & Integration**
12. Complete `UIController` implementation
13. Implement country dropdown population
14. Implement localStorage persistence
15. Add browser locale detection

**Phase 4: Styling & Polish**
16. Implement base print CSS
17. Implement calendar-type-specific CSS
18. Implement control panel CSS
19. Test print output for all calendar types
20. Add responsive design for control panel

**Phase 5: Testing & Refinement**
21. Test all calendar types with different years
22. Test holiday integration for multiple countries
23. Test print output in different browsers
24. Test localStorage persistence
25. Validate HTML/CSS

### 6.2 Testing Approach

**Unit Testing (Manual)**
- Test each calendar generator independently
- Verify date calculations (leap years, ISO weeks)
- Verify holiday detection for multiple countries
- Test edge cases (year boundaries, week boundaries)

**Integration Testing**
- Test UI form submission
- Test calendar type switching
- Test localStorage persistence
- Test browser locale detection

**Print Testing**
- Test in Chrome/Edge (Chromium)
- Test in Firefox
- Test in Safari (if available)
- Verify orientation recommendations
- Verify page breaks
- Verify color printing

**Cross-Browser Testing**
- Chrome/Edge (Chromium)
- Firefox
- Safari
- Verify Intl API compatibility
- Verify date-holidays library compatibility

### 6.3 Development Guidelines

**Code Organization:**
- Use clear section comments in single file
- Group related functions together
- Use consistent naming conventions
- Add JSDoc comments for complex functions

**Naming Conventions:**
- Classes: PascalCase (e.g., `CalendarGenerator`)
- Functions: camelCase (e.g., `generateCalendar`)
- Constants: UPPER_SNAKE_CASE (e.g., `N_TASK_CELLS`)
- CSS classes: kebab-case (e.g., `calendar-daily`)
- IDs: kebab-case (e.g., `control-panel`)

**Error Handling:**
- Validate user inputs (year range, country code)
- Handle missing holiday data gracefully
- Provide user-friendly error messages
- Log errors to console for debugging

**Performance Considerations:**
- Generate calendar HTML as string (faster than DOM manipulation)
- Use innerHTML for single DOM update
- Cache DOM element references
- Minimize holiday lookups (cache results)

---

## 7. Code Organization & Maintainability

### 7.1 Single-File Structure

Despite being a single file, the code will be organized into logical sections with clear boundaries:

```javascript
// ============================================================================
// SECTION: CONFIGURATION & CONSTANTS
// ============================================================================
const CONFIG = {
    DEFAULT_YEAR: new Date().getFullYear(),
    DEFAULT_CALENDAR_TYPE: 'daily_by_month_multiitem',
    MIN_YEAR: 1900,
    MAX_YEAR: 2100,
    TASK_CELLS: {
        daily_by_month_multiitem: 10,
        weekly_multiitem: 12,
        monthly_multiitem: 38,
        multiyear: 31
    }
};

// ============================================================================
// SECTION: UTILITY FUNCTIONS
// ============================================================================
const CalendarUtils = { /* ... */ };

// ============================================================================
// SECTION: HOLIDAY INTEGRATION
// ============================================================================
const HolidayManager = { /* ... */ };

// ============================================================================
// SECTION: BASE CALENDAR GENERATOR
// ============================================================================
class CalendarGenerator { /* ... */ }

// ============================================================================
// SECTION: CALENDAR TYPE IMPLEMENTATIONS
// ============================================================================
class DailyCalendar extends CalendarGenerator { /* ... */ }
class DailyByMonthMultiitemCalendar extends CalendarGenerator { /* ... */ }
// ... other calendar types

// ============================================================================
// SECTION: UI CONTROLLER
// ============================================================================
const UIController = { /* ... */ };

// ============================================================================
// SECTION: INITIALIZATION
// ============================================================================
document.addEventListener('DOMContentLoaded', () => {
    UIController.init();
});
```

### 7.2 Documentation Strategy

**Inline Comments:**
- Section headers with clear boundaries
- Function-level JSDoc comments
- Complex algorithm explanations
- Edge case documentation

**JSDoc Example:**
```javascript
/**
 * Calculates ISO week number for a given date
 * @param {Date} date - The date to calculate week for
 * @returns {Array<number>} [year, week, dayOfWeek] tuple
 * @see https://en.wikipedia.org/wiki/ISO_week_date
 */
getISOWeek(date) {
    // Implementation
}
```

### 7.3 Maintainability Features

**Separation of Concerns:**
- HTML structure (markup)
- CSS styling (presentation)
- JavaScript logic (behavior)
- Clear interfaces between components

**Extensibility:**
- Easy to add new calendar types (extend base class)
- Easy to add new countries (library handles it)
- Easy to modify task cell counts (constants)
- Easy to customize styling (CSS variables possible)

**Debugging Support:**
- Console logging for key operations
- Error messages with context
- Validation feedback to user
- Clear variable names

---

## 8. Technical Specifications

### 8.1 Browser Compatibility

**Minimum Requirements:**
- ES6 (ECMAScript 2015) support
- Intl.DateTimeFormat API
- localStorage API
- CSS Grid/Flexbox
- @media print support

**Supported Browsers:**
- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Opera 76+

### 8.2 Locale Support

**Month Names:**
```javascript
const formatter = new Intl.DateTimeFormat(locale, { month: 'long' });
const monthName = formatter.format(new Date(year, month, 1));
```

**Day Names:**
```javascript
const formatter = new Intl.DateTimeFormat(locale, { weekday: 'short' });
const dayName = formatter.format(date);
```

**Locale Detection:**
```javascript
const locale = navigator.language || 'en-US';
```

### 8.3 Holiday Integration Details

**Country Code Mapping:**
- Use ISO 3166-1 alpha-2 codes (e.g., 'US', 'GB', 'DE')
- Map browser locale to country code (e.g., 'en-US' -> 'US')
- Provide fallback for unsupported countries

**Holiday Detection:**
```javascript
// Check if specific date is holiday
const date = new Date(year, month - 1, day);
const holidayInfo = holidays.isHoliday(date);
const isHoliday = holidayInfo && holidayInfo.length > 0;
```

### 8.4 Data Persistence

**localStorage Schema:**
```javascript
{
    'calendar-country': 'US',           // ISO country code
    'calendar-type': 'daily_by_month_multiitem'  // Calendar type ID
}
```

**Persistence Strategy:**
- Save on every calendar generation
- Load on page initialization
- Fallback to defaults if not found
- Clear on browser cache clear

---

## 9. Implementation Checklist

### 9.1 Core Functionality
- [ ] HTML file structure with all sections
- [ ] External library integration (date-holidays)
- [ ] CalendarUtils implementation
- [ ] HolidayManager implementation
- [ ] CalendarGenerator base class
- [ ] All 6 calendar type implementations
- [ ] UIController implementation

### 9.2 UI Components
- [ ] Control panel HTML structure
- [ ] Calendar type dropdown
- [ ] Year input field
- [ ] Country dropdown with population
- [ ] Generate button with event handler
- [ ] Calendar container for output

### 9.3 Styling
- [ ] Control panel CSS
- [ ] Base calendar CSS
- [ ] Calendar-type-specific CSS
- [ ] Print media queries
- [ ] Responsive design for controls

### 9.4 Features
- [ ] Browser locale detection
- [ ] localStorage persistence
- [ ] Holiday integration
- [ ] Intl API for localization
- [ ] ISO week calculations
- [ ] Page break support

### 9.5 Testing
- [ ] All calendar types generate correctly
- [ ] Holiday highlighting works
- [ ] Print output matches Python versions
- [ ] localStorage persistence works
- [ ] Browser locale detection works
- [ ] Cross-browser compatibility verified

---

## 10. Migration from Python

### 10.1 Feature Parity Matrix

| Feature | Python | JavaScript | Implementation |
|---------|--------|------------|----------------|
| 6 calendar types | ✓ | ✓ | Class-based generators |
| Locale-based names | ✓ | ✓ | Intl.DateTimeFormat API |
| Holiday detection | ✓ | ✓ | date-holidays library |
| Gray background | ✓ | ✓ | CSS classes |
| Red text | ✓ | ✓ | CSS classes |
| A4 print optimization | ✓ | ✓ | CSS @media print |
| Table-based layout | ✓ | ✓ | HTML table generation |
| Embedded CSS | ✓ | ✓ | Style tags in HTML |

### 10.2 Key Differences

**Python Approach:**
- Generates static HTML files
- Uses command-line arguments
- Requires Python runtime
- Uses wkhtmltopdf for PDF generation

**JavaScript Approach:**
- Generates dynamic HTML in browser
- Uses web form for inputs
- Runs in any modern browser
- Uses browser print dialog for PDF

### 10.3 Advantages of JavaScript Version

1. **No Installation Required**: Runs in any browser
2. **Interactive**: Change parameters without regenerating
3. **Instant Preview**: See results immediately
4. **Portable**: Single file, easy to share
5. **Cross-Platform**: Works on any OS with browser
6. **User-Friendly**: GUI instead of command-line

---

## 11. Future Enhancements (Out of Scope)

Potential features for future versions:

1. **Custom Task Columns**: Allow user to specify number of task cells
2. **Color Themes**: Multiple color schemes for printing
3. **Custom Holidays**: Add personal holidays/events
4. **Export Options**: Save as HTML file, not just print
5. **Multiple Years**: Generate multiple years at once
6. **Calendar Customization**: Font size, cell height adjustments
7. **Week Start Day**: Choose Monday vs Sunday start
8. **Holiday Tooltips**: Show holiday names on hover
9. **Print Preview**: Show preview before printing
10. **Responsive Calendar View**: Mobile-friendly display

---

## 12. Conclusion

This architecture provides a comprehensive blueprint for implementing a single-file HTML/JavaScript calendar generator that matches the functionality of the existing Python scripts while adding browser-based interactivity and ease of use.

**Key Design Principles:**
- **Simplicity**: Single file, no build process
- **Maintainability**: Clear structure, well-documented
- **Extensibility**: Easy to add new calendar types
- **Compatibility**: Works in all modern browsers
- **Print-Optimized**: Matches Python output quality

**Implementation Readiness:**
The architecture is complete and ready for implementation. All components are specified with sufficient detail for a developer to begin coding immediately.

---

## Appendix A: Calendar Type Specifications

### A.1 Daily Calendar
- **Layout**: 12 rows (months) × 31 columns (days max)
- **Orientation**: Landscape
- **Cell Content**: Day number only
- **Special Styling**: Weekends and holidays highlighted
- **Page Breaks**: None (single page)

### A.2 Daily by Month Multiitem
- **Layout**: 12 separate month tables, each with days as rows
- **Columns**: Day number, day name, 10 task cells, notes column
- **Orientation**: Portrait
- **Cell Content**: Day number, abbreviated day name
- **Special Styling**: Weekends and holidays highlighted
- **Page Breaks**: After each month

### A.3 Weekly Calendar
- **Layout**: Weeks grouped by month
- **Orientation**: Landscape
- **Cell Content**: Date range (start - end), ISO week number
- **Special Styling**: End date in red
- **Page Breaks**: None (single page)

### A.4 Weekly Multiitem
- **Layout**: All weeks in year with 12 task columns
- **Orientation**: Portrait
- **Cell Content**: Date range, ISO week number
- **Special Styling**: Vertical month labels
- **Page Breaks**: None (single page)

### A.5 Monthly Multiitem
- **Layout**: 38 task rows × 12 month columns
- **Orientation**: Portrait
- **Cell Content**: Month abbreviations (first letter)
- **Special Styling**: Grid layout
- **Page Breaks**: None (single page)

### A.6 Multiyear
- **Layout**: 31 task rows × 10 year columns
- **Orientation**: Landscape
- **Cell Content**: Year numbers
- **Special Styling**: Grid layout
- **Page Breaks**: None (single page)

---

## Appendix B: CSS Class Reference

### B.1 Day Type Classes
- `.day-cell` - Regular weekday
- `.saturday-cell` - Saturday
- `.sunday-cell` - Sunday
- `.holiday-cell` - Public holiday

### B.2 Content Classes
- `.day-digit` - Day number
- `.saturday-digit` - Saturday day number
- `.sunday-digit` - Sunday day number (red, bold)
- `.holiday-digit` - Holiday day number (red)

### B.3 Layout Classes
- `.month-cell` - Month label cell
- `.week-cell` - Week cell
- `.checkmark-cell` - Task checkbox cell
- `.legend-cell` - Task legend cell
- `.empty-cell` - Empty spacer cell

### B.4 Utility Classes
- `.no-print` - Hidden when printing
- `.pagebreak` - Force page break after element

---

## Appendix C: Configuration Constants

```javascript
const CONFIG = {
    // Year constraints
    DEFAULT_YEAR: new Date().getFullYear(),
    MIN_YEAR: 1900,
    MAX_YEAR: 2100,
    
    // Default selections
    DEFAULT_CALENDAR_TYPE: 'daily_by_month_multiitem',
    DEFAULT_COUNTRY: 'US',
    
    // Task cell counts per calendar type
    TASK_CELLS: {
        daily_by_month_multiitem: 10,
        weekly_multiitem: 12,
        monthly_multiitem: 38,
        multiyear: 31
    },
    
    // localStorage keys
    STORAGE_KEYS: {
        country: 'calendar-country',
        calendarType: 'calendar-type'
    },
    
    // Calendar type metadata
    CALENDAR_TYPES: {
        daily: {
            name: 'Daily (Year-at-a-glance)',
            orientation: 'landscape',
            class: 'calendar-daily'
        },
        daily_by_month_multiitem: {
            name: 'Daily by Month (Multi-task)',
            orientation: 'portrait',
            class: 'calendar-daily-by-month-multiitem'
        },
        weekly: {
            name: 'Weekly (Single-task)',
            orientation: 'landscape',
            class: 'calendar-weekly'
        },
        weekly_multiitem: {
            name: 'Weekly (Multi-task)',
            orientation: 'portrait',
            class: 'calendar-weekly-multiitem'
        },
        monthly_multiitem: {
            name: 'Monthly (Multi-task)',
            orientation: 'portrait',
            class: 'calendar-monthly-multiitem'
        },
        multiyear: {
            name: 'Multi-year (10 years)',
            orientation: 'landscape',
            class: 'calendar-multiyear'
        }
    }
};
```

---

**Document Version**: 1.0  
**Date**: 2025-12-30  
**Status**: Ready for Implementation
