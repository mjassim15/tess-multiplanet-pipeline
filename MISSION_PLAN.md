# 🎯 Mission Plan: Fix and Enhance Multi-Planet Transit Detection Pipeline

> **Quick Reference**: This plan guides us cell-by-cell through fixing the pipeline. Each section shows what to do, what to learn, and how to verify success. Use this as your roadmap!

---

## 📋 Mission Objective

**Goal**: Fix the Jupyter notebook pipeline to make it functional, portable, and ready for LEO vetting integration, while learning Python fundamentals and understanding the scientific logic.

**Success Criteria**: 
- ✅ Pipeline runs end-to-end without errors
- ✅ All hard-coded paths replaced with configurable alternatives  
- ✅ Both TLS and blind search results saved to CSV files
- ✅ Unified results output created for LEO integration
- ✅ No undefined variables or dead code
- ✅ Works on any machine (portable)

---

## 🗺️ Execution Strategy: Cell-by-Cell Approach

**How to Use This Plan**:
- Work through each block sequentially
- For each cell: **Explain → Identify → Fix → Verify**
- Check off items as you complete them
- Refer back to this plan when you need context

---

## 📦 BLOCK 1: Setup and Imports

### ✅ Cell 0: Imports and Configuration
**Status**: COMPLETED

**What We Did**:
- Kept all original imports (scientific project requirements)
- Added configuration section for portable paths
- Created `RESULTS_BASE_PATH` and `TOI_CATALOG_PATH` variables
- Set up kernel environment (tess-pipeline conda environment)

**Key Changes**:
- All paths now use `RESULTS_BASE_PATH` instead of hard-coded `/home/mjassim/Results/`
- Configuration at top makes it easy to customize

---

### ✅ Cell 1: Load TOI Catalog
**Status**: COMPLETED

**What We Did**:
- Used `TOI_CATALOG_PATH` from configuration
- Added comment explaining the function
- Created test cell to display catalog info

**Python Concepts Learned**:
- Pandas DataFrames
- File I/O operations

---

## 🔧 BLOCK 2: Utility Functions

### ✅ Cell 2: `create_tic_folder()`
**Status**: COMPLETED

**What We Did**:
- Fixed hard-coded path to use `RESULTS_BASE_PATH`
- Replaced `subprocess.run(['mkdir', '-p'])` with `os.makedirs()`
- Added comment
- Created test cell to verify folder creation

**Key Changes**:
- Now uses `os.path.join(RESULTS_BASE_PATH, f'TIC {tic_id}')`
- Cross-platform compatible

---

### ✅ Cell 3: `create_periods()`
**Status**: COMPLETED

**What We Did**:
- Added comment explaining return value
- Function works correctly as-is
- Created test cell to verify period extraction

**Python Concepts Learned**:
- DataFrame boolean indexing
- Converting DataFrame column to NumPy array

---

### ✅ Cell 4: `retrieve_tic_data()`
**Status**: COMPLETED

**What We Did**:
- Fixed typo: "Retreiving" → "Retrieving"
- Cleaned up comments and formatting
- Function logic is correct
- Created test cell to verify data retrieval

**Python Concepts Learned**:
- Lightkurve API usage
- Data filtering with boolean arrays

---

### ✅ Cell 5: `plot_lightcurve()`
**Status**: COMPLETED

**What We Did**:
- Fixed hard-coded path to use `RESULTS_BASE_PATH`
- Cleaned up formatting
- Removed commented-out code
- Added brief comment

**Key Changes**:
- Now uses `os.path.join(RESULTS_BASE_PATH, f'TIC {tic}', 'Lightcurve')`
- Portable across different machines

---

### ✅ Cell 6: `get_lightcurve()`
**Status**: COMPLETED

**What We Did**:
- Added comment explaining the function
- Cleaned up formatting
- Function works correctly as-is

**Python Concepts Learned**:
- NumPy array conversion
- Object attribute access
- Tuple returns

---

## 🔬 BLOCK 3: Data Processing

### 🔄 Cell 7: Dead Code
**Status**: PENDING

**What to Do**:
- **DELETE THIS CELL** - it has undefined variables and is never used
- The actual function is in Cell 8

**Why**: This is leftover code with undefined `star_data`, `time`, `flux` variables.

---

### 🔄 Cell 8: `detrend_lightcurve()`
**Status**: PENDING

**Issues to Fix**:
- Hard-coded path: `/home/mjassim/Results/TIC {tic}/DetrendedFlux`

**What to Learn**:
- Wotan detrending algorithm
- Matplotlib subplots
- Function parameters and return values

**Expected Fix**:
```python
folder_path_2 = os.path.join(RESULTS_BASE_PATH, f'TIC {tic}', 'DetrendedFlux')
```

---

### 🔄 Cell 9: `get_stellar_params()`
**Status**: PENDING

**What to Review**:
- Catalog lookup functions
- Tuple unpacking
- Print statements for debugging

**Python Concepts**:
- Multiple return values
- Tuple unpacking: `a, b, c = function()`

**Note**: Function works, add comments explaining stellar parameters.

---

### 🔄 Cell 10: `longest_interval()`
**Status**: PENDING

**What to Review**:
- Algorithm for finding continuous data gaps
- NumPy array operations
- Function documentation

**Python Concepts**:
- NumPy `diff()`, `where()`, `hstack()`
- Algorithm logic for gap detection

**Note**: Function has good docstring, just needs explanation.

---

## 🔍 BLOCK 4: Transit Search (CRITICAL)

### 🔄 Cell 11: `tls_search()` ⚠️ HIGH PRIORITY
**Status**: PENDING

**Issues to Fix**:
1. **Hard-coded paths** (multiple locations):
   - `/home/mjassim/Results/TIC {tic}/TLS Results/`
   - `/home/mjassim/Results/TIC {tic}/TLS Results/ Run {run}`
2. **MISSING CSV OUTPUT** - Results are collected but never saved!
   - Lists are created: `tls_periods`, `tls_epochs`, etc.
   - But never written to file (unlike `blind_search()`)

**What to Learn**:
- Transit Least Squares algorithm
- Iterative planet removal
- Dictionary access from results object
- Array masking with boolean arrays
- CSV file writing

**Expected Fixes**:
1. Replace all paths with `os.path.join(RESULTS_BASE_PATH, ...)`
2. **ADD CSV output** at end of function (similar to `blind_search()`):
```python
# Create DataFrame and save to CSV
df_tls = pd.DataFrame({
    "Period": tls_periods,
    "Duration": tls_durations,
    "SNR": tls_snrs,
    "Depth": tls_depths,
    "Epoch": tls_epochs
})
csv_filename = os.path.join(RESULTS_BASE_PATH, f'TIC {tic}', 'TLS_Results.csv')
df_tls.to_csv(csv_filename, index=False)
```

**Note**: This is the most critical fix - currently TLS results are lost!

---

### 🔄 Cell 12: `blind_search()`
**Status**: PENDING

**Issues to Fix**:
- Hard-coded paths (multiple locations)

**What to Review**:
- Blind search algorithm
- Result aggregation into DataFrame
- CSV file writing

**Expected Fix**:
Replace paths with `os.path.join(RESULTS_BASE_PATH, ...)`

**Note**: CSV output already works, just needs path fix.

---

## 🎛️ BLOCK 5: Orchestration

### 🔄 Cell 13: `run_search()`
**Status**: PENDING

**What to Review**:
- Main pipeline function
- Function composition
- Data flow through pipeline

**Python Concepts**:
- Function calls and return values
- Variable assignment from function returns
- Pipeline design pattern

**Note**: This is the orchestrator - calls all other functions in sequence.

---

### 🔄 Cell 14: `create_sectors()`
**Status**: PENDING

**What to Review**:
- String splitting
- List operations
- DataFrame row access

**Python Concepts**:
- `.split()` method
- `.iloc[0]` for first row
- List length with `len()`

---

### 🔄 Cell 15: `handle_error()`
**Status**: PENDING

**Issues to Fix**:
- **CRITICAL**: `error_ids` is referenced but never initialized!

**What to Do**:
- Add `error_ids = []` before this cell (or in Cell 16)

**Expected Fix**:
Add new cell before Cell 15:
```python
# Initialize error tracking list
error_ids = []
```

---

## 🚀 BLOCK 6: Execution and Testing

### 🔄 Cells 16-23: Data Preparation
**Status**: PENDING

**What to Review**:
- List operations
- Array conversions
- Data type handling

**Python Concepts**:
- `.tolist()` method
- `np.array()` conversion
- `np.sort()`, `np.unique()`
- List comprehensions

---

### 🔄 Cells 24-27: Batch Processing
**Status**: PENDING

**What to Test**:
- Run on 1-2 test TIC IDs
- Verify all outputs created:
  - ✅ Raw light curve plot
  - ✅ Detrended flux plot  
  - ✅ TLS results (plots + CSV) ⚠️ Currently missing CSV!
  - ✅ Blind search results (plots + CSV)
  - ✅ Unified results file (to be created)

**Test Targets**:
- Use small test list: `[231663901, 149603524]` (from Cell 24)

---

## 📊 Progress Tracking

### Completed ✅
- [x] Cell 0: Imports and Configuration
- [x] Cell 1: Load TOI Catalog
- [x] Cell 2: create_tic_folder()
- [x] Cell 3: create_periods()
- [x] Cell 4: retrieve_tic_data()
- [x] Cell 5: plot_lightcurve()
- [x] Cell 6: get_lightcurve()
- [x] Test cells added for Cells 1-5

### In Progress 🔄
- [ ] Cell 7: Remove dead code (detrend_lightcurve old version)
- [ ] Cell 8: detrend_lightcurve()
- [ ] Cell 9: get_stellar_params()
- [ ] Cell 10: longest_interval()
- [ ] Cell 11: tls_search() ⚠️ CRITICAL (needs CSV output)
- [ ] Cell 12: blind_search()
- [ ] Cell 13: run_search()
- [ ] Cell 14: create_sectors()
- [ ] Cell 15: handle_error() (needs error_ids initialization)
- [ ] Cells 16-23: Data preparation
- [ ] Cells 24-27: Testing

---

## 🎓 Learning Outcomes Checklist

By the end, you should understand:
- [ ] Python import system and library usage
- [ ] Function definition and calling
- [ ] Data structures: lists, arrays, DataFrames
- [ ] File I/O operations
- [ ] Path handling and portability
- [ ] Error handling basics
- [ ] Scientific pipeline workflow
- [ ] Transit detection algorithms

---

## 🔧 Quick Reference: Common Fixes

### Path Fix Pattern
**Before**: `f'/home/mjassim/Results/TIC {tic}/subfolder'`  
**After**: `os.path.join(RESULTS_BASE_PATH, f'TIC {tic}', 'subfolder')`

### Directory Creation Pattern
**Before**: `subprocess.run(['mkdir', '-p', path])`  
**After**: `os.makedirs(path, exist_ok=True)`

### Configuration Variables
- `RESULTS_BASE_PATH`: Set via environment variable or defaults to `./Results`
- `TOI_CATALOG_PATH`: Path to TOI catalog file

---

## 📝 Notes Section

**Add your own notes here as you work through the cells:**

- Cell 0 completed: Added configuration, set up conda environment (tess-pipeline)
- Cell 1 completed: Used TOI_CATALOG_PATH, added test cell
- Cell 2 completed: Fixed paths, replaced subprocess with os.makedirs, added test
- Cell 3 completed: Added comment, added test cell
- Cell 4 completed: Fixed typo, cleaned up, added test cell
- Cell 5 completed: Fixed hard-coded paths, cleaned up formatting
- Cell 6 completed: Added comment, cleaned up
- Test cells working: All test cells verify functions correctly

---

## 🆘 Troubleshooting

**Common Issues**:
1. **Import errors**: Make sure all libraries are installed in conda environment (`conda install pandas numpy matplotlib scipy astropy` then `pip install lightkurve wotan transitleastsquares`)
2. **Kernel issues**: Use conda environment "tess-pipeline" in Cursor
3. **File not found**: Check that `toicatalogue.csv` is in the same directory as notebook
4. **Path errors**: Use `os.path.join()` for cross-platform compatibility
5. **API errors**: Lightkurve may need internet connection and MAST authentication

---

**Last Updated**: After Cell 6 completion  
**Next Step**: Proceed to Cell 7 (remove dead code) or Cell 8 (detrend_lightcurve)




