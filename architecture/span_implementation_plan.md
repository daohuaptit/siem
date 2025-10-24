
# Implementation Plan: Span Compatibility Fix

## Overview
This document provides a step-by-step implementation plan for replacing `std::span` usage with an iterator-based approach in the `indexer_connector` module.

## Prerequisites
- Access to the Wazuh SIEM source code
- Build environment with g++ 9.4.0
- CMake build system
- Basic C++ development tools

## Implementation Steps

### Step 1: Environment Setup and Backup

#### 1.1 Create Backup
```bash
# Create a backup of the current implementation
cp src/shared_modules/indexer_connector/src/indexerConnectorSyncImpl.hpp \
   src/shared_modules/indexer_connector/src/indexerConnectorSyncImpl.hpp.backup

# Create a git branch for changes
git checkout -b fix/span-compatibility
```

#### 1.2 Verify Current State
```bash
# Attempt to build to confirm the error
make clean
make server 2>&1 | grep -A5 -B5 "span.*No such file"
```

### Step 2: Header File Modifications

#### 2.1 Remove Span Include
**File**: `src/shared_modules/indexer_connector/src/indexerConnectorSyncImpl.hpp`

**Location**: Line 25
```cpp
// BEFORE:
#include <span>

// AFTER:
// Remove this line entirely
```

#### 2.2 Verify Other Includes
Ensure all other necessary includes are present:
```cpp
#include <iterator>    // For std::distance, std::next
#include <algorithm>   // For std::copy, std::transform if needed
#include <vector>      // For std::vector operations
```

### Step 3: Function Signature Updates

#### 3.1 Update processBulkChunk Function Signature
**Location**: Line 275

**Before:**
```cpp
void processBulkChunk(std::string_view data, const std::span<size_t>& boundaries)
```

**After:**
```cpp
template<typename Iterator>
void processBulkChunk(std::string_view data, Iterator boundaries_begin, Iterator boundaries_end)
```

#### 3.2 Update Function Documentation
Add documentation for the new template parameter:
```cpp
/**
 * Process a chunk of bulk data with boundary information.
 * 
 * @param data The bulk data to process
 * @param boundaries_begin Iterator to the beginning of boundary positions
 * @param boundaries_end Iterator to the end of boundary positions
 * @tparam Iterator Type of iterator (typically std::vector<size_t>::iterator or const_iterator)
 */
```

### Step 4: Split Function Modifications

#### 4.1 Update splitAndProcessBulk Function
**Location**: Lines 216-273

**Before:**
```cpp
void splitAndProcessBulk()
{
    const size_t totalOperations = m_boundaries.size();
    if (totalOperations <= 1)
    {
        throw IndexerConnectorException(
            "Cannot split bulk data with less than two operations. Consider increasing http.max_content_length in "
            "Wazuh-Indexer settings.");
    }
    logDebug2(IC_NAME, "Splitting %zu operations into two halves", totalOperations);

    const size_t midPoint = totalOperations / 2;
    std::span<size_t> firstBoundaries(m_boundaries.begin(), m_boundaries.begin() + midPoint);
    const size_t firstEndPos = m_boundaries[midPoint - 1];
    std::string_view firstHalf(m_bulkData.data(), firstEndPos);
    std::span<size_t> secondBoundaries(m_boundaries.begin() + midPoint, m_boundaries.end());
    const size_t secondStartPos = m_boundaries[midPoint - 1];
    std::string_view secondHalf(m_bulkData.data() + secondStartPos, m_bulkData.size() - secondStartPos);
    bool allProcessed = true;

    if (!firstHalf.empty() && !firstBoundaries.empty())
    {
        try
        {
            processBulkChunk(firstHalf, firstBoundaries);
        }
        catch (const IndexerConnectorException& e)
        {
            logError(IC_NAME, "Failed to process first half: %s", e.what());
            allProcessed = false;
            throw;
        }
    }
    if (!secondHalf.empty() && !secondBoundaries.empty())
    {
        try
        {
            processBulkChunk(secondHalf, secondBoundaries);
        }
        catch (const IndexerConnectorException& e)
        {
            logError(IC_NAME, "Failed to process second half: %s", e.what());
            allProcessed = false;
            throw;
        }
    }
    // ... rest of function
}
```

**After:**
```cpp
void splitAndProcessBulk()
{
    const size_t totalOperations = m_boundaries.size();
    if (totalOperations <= 1)
    {
        throw IndexerConnectorException(
            "Cannot split bulk data with less than two operations. Consider increasing http.max_content_length in "
            "Wazuh-Indexer settings.");
    }
    logDebug2(IC_NAME, "Splitting %zu operations into two halves", totalOperations);

    const size_t midPoint = totalOperations / 2;
    auto firstBoundaries_begin = m_boundaries.begin();
    auto firstBoundaries_end = m_boundaries.begin() + midPoint;
    const size_t firstEndPos = m_boundaries[midPoint - 1];
    std::string_view firstHalf(m_bulkData.data(), firstEndPos);
    auto secondBoundaries_begin = m_boundaries.begin() + midPoint;
    auto secondBoundaries_end = m_boundaries.end();
    const size_t secondStartPos = m_boundaries[midPoint - 1];
    std::string_view secondHalf(m_bulkData.data() + secondStartPos, m_bulkData.size() - secondStartPos);
    bool allProcessed = true;

    if (!firstHalf.empty() && std::distance(firstBoundaries_begin, firstBoundaries_end) > 0)
    {
        try
        {
            processBulkChunk(firstHalf, firstBoundaries_begin, firstBoundaries_end);
        }
        catch (const IndexerConnectorException& e)
        {
            logError(IC_NAME, "Failed to process first half: %s", e.what());
            allProcessed = false;
            throw;
        }
    }
    if (!secondHalf.empty() && std::distance(secondBoundaries_begin, secondBoundaries_end) > 0)
    {
        try
        {
            processBulkChunk(secondHalf, secondBoundaries_begin, secondBoundaries_end);
        }
        catch (const IndexerConnectorException& e)
        {
            logError(IC_NAME, "Failed to process second half: %s", e.what());
            allProcessed = false;
            throw;
        }
    }
    // ... rest of function unchanged
}
```

### Step 5: ProcessBulkChunk Function Updates

#### 5.1 Update Recursive Splitting Logic
**Location**: Lines 275-344

**Before:**
```cpp
void processBulkChunk(std::string_view data, const std::span<size_t>& boundaries)
{
    std::string url;
    url += m_selector->getNext();
    url += "/_bulk?refresh=wait_for";
    bool needToRetry = false;

    const auto onSuccess = [](const std::string& response)
    {
        logDebug2(IC_NAME, "Chunk processed successfully: %s", response.c_str());
    };
    const auto onError = [this, &needToRetry, boundaries](const std::string& error, const long statusCode)
    {
        logError(IC_NAME, "Chunk processing failed: %s, status code: %ld", error.c_str(), statusCode);
        if (statusCode == HTTP_CONTENT_LENGTH)
        {
            if (boundaries.size() > 1)
            {
                logDebug2(IC_NAME, "Chunk still too large, splitting recursively");
                const size_t midPoint = boundaries.size() / 2;
                std::span<size_t> firstBoundaries(boundaries.begin(),
                                                  boundaries.begin() + static_cast<long>(midPoint));
                const size_t firstEndPos = boundaries[midPoint - 1];
                std::string_view firstHalf(m_bulkData.data(), firstEndPos);
                std::span<size_t> secondBoundaries(boundaries.begin() + static_cast<long>(midPoint),
                                                   boundaries.end());
                const size_t secondStartPos = boundaries[midPoint - 1];
                std::string_view secondHalf(m_bulkData.data() + secondStartPos, m_bulkData.size() - secondStartPos);
                processBulkChunk(firstHalf, firstBoundaries);
                processBulkChunk(secondHalf, secondBoundaries);
                return;
            }
            logError(IC_NAME, "Single operation too large for server limits");
            throw IndexerConnectorException("Single operation exceeds server limits");
        }
        // ... rest of error handling
    };
    // ... rest of function
}
```

**After:**
```cpp
template<typename Iterator>
void processBulkChunk(std::string_view data, Iterator boundaries_begin, Iterator boundaries_end)
{
    std::string url;
    url += m_selector->getNext();
    url += "/_bulk?refresh=wait_for";
    bool needToRetry = false;

    const auto onSuccess = [](const std::string& response)
    {
        logDebug2(IC_NAME, "Chunk processed successfully: %s", response.c_str());
    };
    const auto onError = [this, &needToRetry, boundaries_begin, boundaries_end](const std::string& error, const long statusCode)
    {
        logError(IC_NAME, "Chunk processing failed: %s, status code: %ld", error.c_str(), statusCode);
        if (statusCode == HTTP_CONTENT_LENGTH)
        {
            const size_t boundary_count = std::distance(boundaries_begin, boundaries_end);
            if (boundary_count > 1)
            {
                logDebug2(IC_NAME, "Chunk still too large, splitting recursively");
                const size_t midPoint = boundary_count / 2;
                auto firstBoundaries_begin = boundaries_begin;
                auto firstBoundaries_end = std::next(boundaries_begin, midPoint);
                const size_t firstEndPos = *std::next(boundaries_begin, midPoint - 1);
                std::string_view firstHalf(m_bulkData.data(), firstEndPos);
                auto secondBoundaries_begin = std::next(boundaries_begin, midPoint);
                auto secondBoundaries_end = boundaries_end;
                const size_t secondStartPos = *std::next(boundaries_begin, midPoint - 1);
                std::string_view secondHalf(m_bulkData.data() + secondStartPos, m_bulkData.size() - secondStartPos);
                processBulkChunk(firstHalf, firstBoundaries_begin, firstBoundaries_end);
                processBulkChunk(secondHalf, secondBoundaries_begin, secondBoundaries_end);
                return;
            }
            logError(IC_NAME, "Single operation too large for server limits");
            throw IndexerConnectorException("Single operation exceeds server limits");
        }
        // ... rest of error handling unchanged
    };
    // ... rest of function unchanged
}
```

### Step 6: Boundary Access Updates

#### 6.1 Update Boundary Array Access
**Location**: Throughout the function where boundaries[i] is used

**Before:**
```cpp
const size_t firstEndPos = boundaries[midPoint - 1];
const size_t secondStartPos = boundaries[midPoint - 1];
```

**After:**
```cpp
const size_t firstEndPos = *std::next(boundaries_begin, midPoint - 1);
const size_t secondStartPos = *std::next(boundaries_begin, midPoint - 1);
```

### Step 7: Template Implementation

#### 7.1 Add Template Implementation to Header
**Location**: End of the class definition in the header file

```cpp
// Explicit template instantiation for common iterator types
template void IndexerConnectorSyncImpl<...>::processBulkChunk(
    std::string_view data, 
    std::vector<size_t>::iterator boundaries_begin, 
    std::vector<size_t>::iterator boundaries_end);

template void IndexerConnectorSyncImpl<...>::processBulkChunk(
    std::string_view data, 
    std::vector<size_t>::const_iterator boundaries_begin, 
    std::vector<size_t>::const_iterator boundaries_end);
```

### Step 8: Build and Test

#### 8.1 Clean Build
```bash
make clean
make server
```

#### 8.2 Verify Compilation
```bash
# Check for any remaining compilation errors
make server 2>&1 | grep -i error
```

#### 8.3 Run Unit Tests
```bash
# Run indexer connector specific tests
make test ARGS="-R indexer_connector"
```

#### 8.4 Integration Testing
```bash
# Run full test suite
make test
```

### Step 9: Performance Validation

#### 9.1 Build Benchmark
```bash
# Build with debug symbols for profiling
make clean
make CMAKE_BUILD_TYPE=RelWithDebInfo server
```

#### 9.2 Performance Comparison
```bash
# Run performance benchmarks (if available)
./src/shared_modules/indexer_connector/benchmarks/benchmark_span_vs_iterators
```

### Step 10: Documentation and Code Review

#### 10.1 Update Code Comments
Add comments explaining the iterator-based approach:
```cpp
// Using iterator pairs instead of std::span for C++17 compatibility
// This provides the same functionality as span while working with g++ 9.4.0
```

#### 10.2 Update Architecture Documentation
Update the architecture documents to reflect the changes:
- Update ADR-001 with implementation results
- Add lessons learned to the span compatibility analysis

#### 10.3 Code Review Checklist
- [ ] All span references removed
- [ ] Iterator-based implementation complete
- [ ] Template functions properly instantiated
- [ ] No compilation errors
- [ ] All tests passing
- [ ] Performance benchmarks acceptable
- [ ] Documentation updated

### Step 11: Deployment Preparation

#### 11.1 Create Pull Request
```bash
git add -A
git commit -m "Fix: Replace std::span with iterator-based approach for C++17 compatibility

- Removed #include <span> dependency
- Implemented iterator-based boundary processing
- Added template functions for flexibility
- Maintained existing functionality and performance
- Fixed compilation issue with g++ 9.4.0

Resolves: Indexer connector compilation error due to missing <span> header"
```

#### 11.2 Review and Merge
- Submit for code review
- Address any review comments
- Merge to main branch after approval

## Troubleshooting Guide

### Common Issues and Solutions

#### Issue 1: Template Instantiation Errors
**Symptom**: Undefined reference to template function
**Solution**: Add explicit template instantiations at the end of the source file

#### Issue 2: Iterator Invalidation
**Symptom**: Runtime crashes or memory corruption
**Solution**: Ensure iterators remain valid throughout their usage scope

#### Issue 3: Off-by-One Errors
**Symptom**: Incorrect boundary calculations
**Solution**: Carefully review iterator arithmetic and add comprehensive tests

#### Issue 4: Performance Regression
**Symptom**: Slower execution after changes
**Solution**: Profile and optimize critical paths, consider compiler optimizations

### Debug Commands

#### Check Template Instantiation
```bash
nm -C libindexer_connector.so | grep processBulkChunk
```

#### Verify Iterator Usage
```bash
gdb -batch -ex "break processBulkChunk" -ex "run" --args ./test_indexer_connector
```

#### Memory Validation
```bash
valgrind --tool=memcheck --leak-check=full ./test_indexer_connector
```

## Success Criteria

### Build Success
- [ ] Project compiles without errors
- [ ] No warnings related to span or iterators
- [ ] All linker errors resolved

### Functional Correctness
- [ ] All existing unit tests pass
- [ ] Integration tests successful
- [ ] No regression in indexer connector functionality

### Performance Requirements
- [ ] No significant performance degradation (< 5%)
- [ ] Memory usage unchanged
- [ ] Build time acceptable

### Code Quality
- [ ] Code follows project coding standards
- [ ] Documentation updated and accurate
- [ ] No new static analysis warnings

## Rollback Plan

If issues arise during implementation:

1. **Immediate Rollback**:
   ```bash
   git checkout main
   git reset --hard HEAD~1
   ```

2. **Alternative Approach**: Consider custom span implementation if iterator approach fails

3. **Compiler Upgrade**: Evaluate upgrading to GCC 10+ if other solutions are insufficient

## Timeline Estimate

- **Step 1-2**: Environment setup and header changes (30 minutes)
- **Step 3-4**: Function signature and split function updates (2 hours)
- **Step 5-6**: ProcessBulkChunk and boundary access updates (3 hours)
- **Step 7-8**: Template implementation and build testing (2 hours)
- **Step 9-10**: Performance validation and documentation (1 hour)
- **Step 11**: Deployment preparation (30 minutes)

**Total Estimated Time**: 7-8 hours

## Resources Required

- **Developer**: 1 C++ developer with template and iterator experience
- **Environment**: Build environment with g++ 9.4.0
- **Testing**: Access to test suite and benchmarking tools
- **Review**: Code reviewer familiar with C++17 and the codebase

## Conclusion

This implementation plan provides a comprehensive approach to resolving the span compatibility issue while maintaining code quality, performance, and functionality. The iterator-based approach ensures compatibility with the current build environment and provides a clear path for future enhancements.
