
# ADR-001: Span Compatibility Fix for Indexer Connector

## Status
Accepted

## Context
The Wazuh SIEM project's `indexer_connector` module uses C++20's `std::span` feature for creating non-owning views over contiguous sequences. However, the current build environment uses g++ 9.4.0, which has incomplete C++20 support and does not include the `<span>` header, causing compilation failures.

## Decision
We will replace `std::span` usage with an iterator-based approach using standard C++17 features.

## Consequences

### Positive
- **Compatibility**: Works with current compiler (g++ 9.4.0)
- **Safety**: Maintains type safety and avoids raw pointers
- **Standards Compliance**: Uses well-established C++17 patterns
- **Maintenance**: No additional dependencies or custom implementations
- **Performance**: Minimal performance impact compared to span
- **Testing**: Reduces testing scope to modified components only

### Negative
- **Code Changes**: Requires modification of function signatures and implementations
- **Expressiveness**: Slightly less expressive than span syntax
- **Learning Curve**: Developers need to understand iterator-based patterns

## Detailed Implementation Plan

### Files to Modify
1. `src/shared_modules/indexer_connector/src/indexerConnectorSyncImpl.hpp`
   - Remove `#include <span>`
   - Replace span declarations with iterator pairs
   - Update function signatures
   - Modify span operations to use iterator arithmetic

### Code Changes Required

#### 1. Header Changes
**Before:**
```cpp
#include <span>
// ... other includes
```

**After:**
```cpp
// Remove #include <span>
// ... other includes remain unchanged
```

#### 2. Function Signature Changes
**Before:**
```cpp
void processBulkChunk(std::string_view data, const std::span<size_t>& boundaries)
```

**After:**
```cpp
template<typename Iterator>
void processBulkChunk(std::string_view data, Iterator boundaries_begin, Iterator boundaries_end)
```

#### 3. Span Creation Replacement
**Before:**
```cpp
std::span<size_t> firstBoundaries(m_boundaries.begin(), m_boundaries.begin() + midPoint);
std::span<size_t> secondBoundaries(m_boundaries.begin() + midPoint, m_boundaries.end());
```

**After:**
```cpp
auto firstBoundaries_begin = m_boundaries.begin();
auto firstBoundaries_end = m_boundaries.begin() + midPoint;
auto secondBoundaries_begin = m_boundaries.begin() + midPoint;
auto secondBoundaries_end = m_boundaries.end();
```

#### 4. Span Operations Replacement
**Before:**
```cpp
// Using span.size()
if (boundaries.size() > 1) {
    // Access boundaries[0]
    size_t value = boundaries[0];
}
```

**After:**
```cpp
// Using std::distance
if (std::distance(boundaries_begin, boundaries_end) > 1) {
    // Access *boundaries_begin
    size_t value = *boundaries_begin;
}
```

### Algorithm Impact Assessment

#### splitAndProcessBulk() Function
- **Current Logic**: Splits boundaries vector into two span views
- **New Logic**: Uses iterator pairs to represent the same ranges
- **Impact**: Algorithm logic remains unchanged, only range representation changes

#### processBulkChunk() Function
- **Current Logic**: Processes data chunk with span-based boundaries
- **New Logic**: Processes data chunk with iterator-based boundaries
- **Impact**: Template function maintains flexibility, no performance loss

#### Recursive Splitting Logic
- **Current Logic**: Creates new spans from existing spans
- **New Logic**: Creates new iterator pairs from existing iterators
- **Impact**: Recursive logic preserved, iterator arithmetic replaces span operations

### Performance Considerations

#### Memory Usage
- **Before**: Span objects (typically 2 pointers: data pointer, size)
- **After**: Iterator pairs (2 iterators, typically same size as span)
- **Impact**: No significant memory usage change

#### Runtime Performance
- **Before**: Span operations are compile-time optimized
- **After**: Iterator operations are equally optimized by modern compilers
- **Impact**: Negligible performance difference expected

#### Compilation Time
- **Before**: C++20 template instantiation
- **After**: C++17 template instantiation
- **Impact**: Potentially faster compilation with C++17

### Testing Strategy

#### Unit Tests
1. **Iterator Range Validation**: Verify iterator pairs correctly represent intended ranges
2. **Algorithm Correctness**: Ensure splitting logic produces identical results
3. **Edge Cases**: Test empty ranges, single-element ranges, maximum ranges
4. **Performance Regression**: Benchmark critical paths to ensure no performance loss

#### Integration Tests
1. **Build Verification**: Confirm successful compilation across all target platforms
2. **Functional Testing**: Verify indexer connector functionality remains intact
3. **Memory Safety**: Ensure no memory leaks or access violations
4. **Concurrency Testing**: Validate thread safety of modified components

### Risk Mitigation

#### Technical Risks
1. **Iterator Invalidation**: Ensure iterators remain valid throughout usage
   - **Mitigation**: Use const iterators and validate lifetime guarantees
2. **Off-by-One Errors**: Careful review of iterator arithmetic
   - **Mitigation**: Comprehensive unit testing with boundary conditions
3. **Template Bloat**: Template functions may increase code size
   - **Mitigation**: Profile and optimize if necessary

#### Process Risks
1. **Build Breakage**: Changes may affect dependent modules
   - **Mitigation**: Incremental implementation with frequent testing
2. **Performance Regression**: Unforeseen performance impacts
   - **Mitigation**: Benchmark before and after changes
3. **Maintenance Overhead**: Iterator-based code may be harder to understand
   - **Mitigation**: Add comprehensive comments and documentation

## Alternatives Considered

### Compiler Upgrade (Rejected)
- **Reason**: Requires infrastructure changes beyond project scope
- **Impact**: High risk of breaking existing build environment

### Custom Span Implementation (Rejected)
- **Reason**: Additional maintenance burden and potential for bugs
- **Impact**: Long-term maintenance costs outweigh benefits

### GSL Library Integration (Rejected)
- **Reason**: Adds external dependency with licensing considerations
- **Impact**: Increases project complexity and deployment requirements

## Implementation Timeline

1. **Phase 1**: Code modifications (2-3 days)
   - Update header includes
   - Replace span declarations with iterator pairs
   - Modify function signatures

2. **Phase 2**: Testing and validation (1-2 days)
   - Unit testing of modified components
   - Integration testing with indexer connector
   - Performance benchmarking

3. **Phase 3**: Documentation and review (1 day)
   - Update code documentation
   - Architecture review
   - Final validation

## Success Criteria

1. **Compilation**: Project builds successfully with g++ 9.4.0
2. **Functionality**: Indexer connector maintains all existing functionality
3. **Performance**: No performance regression in critical paths
4. **Compatibility**: Solution works across all supported platforms
5. **Maintainability**: Code remains readable and maintainable

## Future Considerations

### Compiler Upgrade Path
When the project upgrades to a compiler with full C++20 support:
1. The iterator-based implementation can be gradually replaced with `std::span`
2. Template design allows for easy migration
3. No functional changes required, only type substitutions

### Performance Optimization Opportunities
- If profiling reveals performance bottlenecks:
  - Consider custom span implementation optimized for specific use cases
  - Explore compile-time optimizations for iterator operations
  - Evaluate SIMD optimizations for bulk operations

### Code Quality Improvements
- Add range-based algorithms for common operations
- Implement concepts (C++20) when available for better type safety
- Consider span-like wrapper classes for improved readability

## Conclusion

The iterator-based approach provides the most practical solution for resolving the span compatibility issue while maintaining code quality, performance, and compatibility with the current build environment. This decision balances immediate needs with long-term maintainability and provides a clear path for future enhancements.
