# JavaRosa Migration to v5.1.0 - Documentation

## Migration Branch Information

**Branch:** migrate-to-5.1.0
**Created:** 2025-12-27
**Base Commit:** f47d57864 (production branch, latest)
**Current Version:** v3.1.4 (based on v3.1.0 + smap customizations)
**Target Version:** v5.1.0
**Commits Behind Upstream:** 476 commits

## Smap Customizations Summary

**Total Changes:** 29 files modified
**Total Additions:** +418 lines
**Total Deletions:** -120 lines
**Net Change:** +298 lines

### Critical Smap Features (MUST PRESERVE)

1. **GeoCompound Data Type** (commits: 2eac7f40, 1dbb0995)
   - NEW FILE: `GeoCompoundData.java` (138 lines)
   - Purpose: Custom geographic data type stored as strings
   - Files: Constants.java, DataType.java, DataTypeClasses.java, TypeMappings.java, XFormAnswerDataParser.java, XFormAnswerDataSerializer.java

2. **default() XPath Function** (commits: dcf48d61, 05ac7aa4, fe221898, 3bcfd4d0)
   - Purpose: Protects manually-modified default values during validation
   - Files: XPathFuncExpr.java (+12 lines), FormDef.java (validate/initialize flags), EvaluationContext.java, FormInstance.java

3. **device() XPath Function** (commit: 72840ad0)
   - Purpose: Returns "fieldtask" for device identification
   - Files: XPathFuncExpr.java (+2 lines)

4. **Enhanced distance() Function** (commit: 6274d7bc)
   - Purpose: Calculate distance between two geopoints
   - Files: XPathFuncExpr.java (+11 lines), XPathFuncExprGeo.java (new method)

5. **noAddRemove XML Attribute** (commit: 4b31ee37)
   - Purpose: Explicit control over repeat add/remove
   - Files: XFormParser.java

6. **Repeat Reinitialisation** (commit: d5487112)
   - Purpose: Reinitialize repeats for async lookups
   - Files: FormDef.java (+12 lines: reinitialiseRepeat() method), FormEntryModel.java

7. **Form Launch Parameters** (commits: 7bf645f8, 81531fa1, 025fc3a6)
   - Purpose: Pass parameters between forms
   - Files: FormDef.java (+73 lines: populateLaunchModel() method)

8. **Preload Preservation** (commit: 88daec88)
   - Purpose: Don't overwrite preloads with initial instance
   - Files: FormDef.java

9. **Select Choice Loading** (commit: 2b92f91b)
   - Purpose: Use current value if choices not loaded
   - Files: FormEntryPrompt.java

10. **CSV Default Value Error Prevention** (commit: e41a55ec)
    - Purpose: Prevent errors on select multiples from CSV
    - Files: Selection.java

## High-Risk Files Analysis

### CRITICAL RISK: FormDef.java
- **Upstream changes:** 42 commits (v3.1.0 → v5.1.0)
- **Smap changes:** +109 lines
- **Smap features:** reinitialiseRepeat(), populateLaunchModel(), validate/initialize flags, preload preservation
- **Conflict likelihood:** VERY HIGH
- **Strategy:** Preserve all smap methods; integrate into upstream's new initialization flow

### HIGH RISK: XFormParser.java
- **Upstream changes:** 24 commits
- **Smap changes:** +5 lines (noAddRemove attribute)
- **Conflict likelihood:** HIGH
- **Strategy:** Integrate noAddRemove into upstream's attribute parsing pattern

### MEDIUM RISK: XPathFuncExpr.java
- **Upstream changes:** 18 commits
- **Smap changes:** +28 lines (device(), enhanced distance(), default())
- **Conflict likelihood:** MEDIUM
- **Strategy:** Add smap functions alongside upstream functions; merge function handler logic

### LOW RISK FILES:
- GeoCompoundData.java (NEW FILE - no conflicts expected)
- Constants.java, DataType.java (enum additions only)
- XPathFuncExprGeo.java (method addition)
- Selection.java, FormEntryPrompt.java (minor logic changes)

## Documentation Files Created

1. **smap-customizations-full.patch** (1,041 lines)
   - Complete diff of all changes from v3.1.0 to current
   - Use for reference when resolving conflicts

2. **smap-commits.txt**
   - List of all 36 commits since v3.1.0
   - Includes both smap customizations and upstream merges

3. **smap-changes-summary.txt**
   - File-by-file statistics of changes
   - Quick reference for identifying modified files

## Next Steps (Phase 2)

1. **Incremental Merging Strategy:**
   - Option A: Merge v5.1.0 directly and resolve all conflicts
   - Option B: Incremental merges through major versions (v3.2.0 → v4.0.0 → v5.0.0 → v5.1.0)

2. **Recommended: Direct merge to v5.1.0**
   - Single large merge commit
   - All conflicts visible at once
   - Easier to test final result

3. **Conflict Resolution Order:**
   1. Start with low-risk files (Constants.java, DataType.java)
   2. Handle medium-risk files (XPathFuncExpr.java)
   3. Tackle high-risk files last (XFormParser.java, FormDef.java)
   4. Verify GeoCompoundData.java still compiles with new interfaces

## Testing Requirements

After merge completion, must test:

1. **GeoCompound type** - XForm parsing and serialization
2. **default() function** - Protects values during validation
3. **device() function** - Returns "fieldtask"
4. **distance() function** - Two-point distance calculation
5. **noAddRemove attribute** - Repeat behavior control
6. **reinitialiseRepeat()** - Async lookup application
7. **Form launch parameters** - Sub-form data passing
8. **Preload preservation** - Initial instance handling
9. **Select choice loading** - Unloaded choice handling
10. **CSV default values** - No errors on select multiples

## Integration with FieldTask5

After javarosa migration completes:

1. Update FieldTask5 build.gradle to use new version
2. Run full FieldTask5 build
3. Verify all compilation errors resolved
4. Run FieldTask5 test suite
5. Manual testing of key workflows

## Risk Assessment

**Overall Risk Level:** MEDIUM-HIGH

**Highest Risk:** FormDef.java merge conflicts (42 upstream commits vs 109 smap additions)

**Mitigation:**
- Thorough understanding of both upstream and smap changes
- Test each feature individually after merge
- Have rollback plan if merge fails

**Success Probability:** 85%

**Estimated Time:**
- Phase 2 (Merging): 1-2 days
- Phase 3 (Conflict Resolution): 2-3 days
- Phase 4 (Testing): 2-3 days
- Phase 5 (Integration): 1 day
- **Total: 6-9 days**
