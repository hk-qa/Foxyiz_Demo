# FoXYiZ - Task & Test Automation Framework

FoXYiZ is a Python-based, low-code/no-code (LCNC) task and test automation framework designed for Quality Engineering (QE). Built on principles of "What You See Is What You Get" (WYSIWYG) and Explainable AI (XAI), FoXYiZ simplifies test automation for QA Engineers, SDETs, QE Architects, Managers, Leaders, and Developers. It eliminates complex IDEs and coding requirements for non-technical users while delivering powerful automation and analytics.

FoXYiZ breaks automation into a simple formula: **f(x, y) = z**
- **fEngine**: Core engine navigating inputs and outputs.
- **xAutomation**: Built-in automation and AI (e.g., Selenium, Requests, AI APIs).
- **yTodo PADs**: Human-readable test plans, actions, and data in CSV format.
- **zAnalytics**: Results, dashboards, and logs for actionable insights.

## Key Features
- **No IDE Needed**: Automate tests using CSV editors (e.g., Excel, Notepad).
- **Role-Based Design**: Tailored for QA teams, from engineers to leadership.
- **Human-Readable Inputs**: Define tests in CSVs (`y1Plans.csv`, `y2Actions.csv`, `y3Designs.csv`).
- **Comprehensive Outputs**: Results in `zResults.csv`, dashboards in `zDash.html`, logs in `zLog.txt`.
- **AI-Powered**: Supports AI-driven test generation, self-healing, and analytics.
- **Portable**: Single executable (`Foxyiz.exe`, <50 MB) with all dependencies.

## Folder Structure - For a developer. End user does not need Py code as Foxyiz.exe packages it into the executable.
```
FoXYiZ/
├── Foxyiz.exe           # Framework executable
├── fEngine.py           # Core Framework engine
├── fStart.json          # Root configuration file
├── x/                   # Automation scripts (bundled)
│   └── xActions.py      # Reusable automation actions
│   └── xCapa.csv        # Capability list
├── y/                   # Test data and yPADs
│   ├── yPADs_Mix.json   # Example yPAD configuration
│   ├── yPADs_Mix/       # Mix yPAD directory
│   │   ├── y1Plans.csv
│   │   ├── y2Actions.csv
│   │   └── y3Designs.csv
└── z/                   # Results and analytics
    ├── zDash_template.html # Dashboard template
    ├── zLog.txt         # Root-level log
    └── <timestamp>_<yPAD>/ # Results directory (e.g., 20250524_1138_yPADs_Mix/)
        ├── zResults.csv
        ├── zDash.html
        └── zLog.txt
```

## Getting Started

### 1. Setup
- **Download**: Get the FoXYiZ zip file (<50 MB).
- **Unpack**: Extract to a directory, e.g., `C:\Users\<YourName>\Desktop\FoXYiZ\`.
- **Requirements**: Python 3.8+ (used by `Foxyiz.exe`).

### 2. Run the Demo
- Open a command prompt in the `FoXYiZ` directory.
- Execute:
  ```
  Foxyiz.exe --config yPADs_Mix.json
  ```
- **Output**:
  - Loads `yPADs_Mix.json` and CSVs (`y1Plans.csv`, `y2Actions.csv`, `y3Designs.csv`).
  - Generates results in `z/<timestamp>_yPADs_Mix/`:
    - `zResults.csv`: Test results.
    - `zDash.html`: Visual dashboard.
    - `zLog.txt`: Debug logs.

### 3. Customize yPADs
- Edit CSVs in `y/yPADs_Mix/` using a CSV editor.
- Update `y1Plans.csv` (test plans), `y2Actions.csv` (steps), and `y3Designs.csv` (data).
- Re-run:
  ```
  Foxyiz.exe --config yPADs_Mix.json
  ```

### 4. Create a New yPAD
1. **Copy Template**:
   - Duplicate `yPADs_Mix/` to `yPADs_New/`.
   - Copy `yPADs_Mix.json` to `yPADs_New.json`.
2. **Update Configuration** (`yPADs_New.json`):
   ```json
   {
     "input_files": {
       "yPlans": ["y/yPADs_New/y1Plans.csv"],
       "yActions": ["y/yPADs_New/y2Actions.csv"],
       "yDesigns": ["y/yPADs_New/y3Designs.csv"]
     }
   }
   ```
3. **Edit CSVs** (see formats below).
4. **Update `fStart.json`**:
   ```json
   {
     "configs": ["y/yPADs_Mix.json", "y/yPADs_HK.json", "y/yPADs_New.json"],
     "drivers": {
       "chrome": "drivers/chromedriver.exe",
       "firefox": "drivers/geckodriver.exe"
     },
     "thread_count": 4,
     "timeout": 30
   }
   ```
5. **Run**:
   ```
   Foxyiz.exe --config yPADs_New.json
   ```

### 5. Integrate
- **Migrate Tests**: Convert existing tests to FoXYiZ CSV format.
- **Export Results**: Use `zResults.csv` with tools like Jira, xRay, or Jenkins.
- **Extend**: Customize `xActions.py` for advanced automation.

## File Formats

### 1. `fStart.json`
Configures yPADs and settings.
```json
{
  "configs": ["y/yPADs_Mix.json", "y/yPADs_HK.json"],
  "drivers": {
    "chrome": "drivers/chromedriver.exe",
    "firefox": "drivers/geckodriver.exe"
  },
  "thread_count": 4,
  "timeout": 30
}
```

### 2. yPAD JSON (e.g., `yPADs_Mix.json`)
Links to CSV files.
```json
{
  "input_files": {
    "yPlans": ["y/yPADs_Mix/y1Plans.csv"],
    "yActions": ["y/yPADs_Mix/y2Actions.csv"],
    "yDesigns": ["y/yPADs_Mix/y3Designs.csv"]
  }
}
```

### 3. `y1Plans.csv`
Defines test plans.
```
PlanId,DesignId,Run
Plan1,D1,Y
Plan2,D2;N3,Y
Plan3,D4,N
```

### 4. `y2Actions.csv`
Specifies test steps.
```
PlanId,StepId,StepInfo,ActionType,ActionName,Input,Output,Expected
Plan1,1,Open Browser,xSelenium,openBrowser,chrome,,chrome
Plan1,2,Navigate to URL,xSelenium,getUrl,https://example.com,,https://example.com
Plan2,1,Reuse Plan1,xReuse,Plan1,,,Pass1
```

### 5. `y3Designs.csv`
Provides test data.
```
DataName,Type,D1,D2
url1,url,https://example.com,https://test.com
username,string,user1,user2
```

### 6. Outputs
- **zResults.csv**: Test execution details (e.g., `DesignId`, `PlanId`, `Result`).
- **zDash.html**: Interactive dashboard.
- **zLog.txt**: Debug logs.

## AI/LLM Integration
- **Test Generation**: Create CSVs for new yPADs using the formats above.
- **Self-Healing**: Adjust `y2Actions.csv` based on `zResults.csv` failures.
- **A/B Testing**: Add new designs in `y3Designs.csv` for varied scenarios.
- **Exploratory Testing**: Expand `y1Plans.csv` with new `DesignId` values.

## Support
- **Debug**: Review `zLog.txt` for issues.
- **Extend**: Modify `fEngine.py` or `xActions.py` for custom functionality.
- **Contact**: Reach out to the FoXYiZ team for assistance.

---

**FoXYiZ: Automation Simplified**  
f(x, y) = z