# Dynamic Array API

A comprehensive C implementation of a dynamic array (vector) that mimics C++'s `std::vector`. This library provides a type-agnostic, resizable array container with full memory management capabilities.

## Features

- **Type-agnostic**: Works with any element type (primitives, structs, pointers)
- **Dynamic resizing**: Automatic capacity management with configurable growth strategy
- **Full STL-like API**: Familiar interface for developers coming from C++
- **Error handling**: Comprehensive error codes and reporting
- **Memory management**: Support for custom destructors and copy functions
- **Advanced operations**: Sorting, searching, filtering, and more
- **Iterator support**: Index-based iteration interface
- **Zero-copy operations**: Detach and append operations for efficiency

## Building

### With GCC/Clang
```bash
gcc -c vector.c -o vector.o
gcc -c main.c -o main.o
gcc vector.o main.o -o vector_demo
./vector_demo
```

### With Make
```bash
make
```

## API Overview

### Creation and Destruction

```c
Vector vector_create(size_t element_size, VectorElementDestroyFunc destroy_func);
Vector vector_create_with_capacity(size_t element_size, size_t capacity, 
                                   VectorElementDestroyFunc destroy_func);
void vector_destroy(Vector vec);
```

Creates a new vector or destroys an existing one. The destroy function is called for each element when the vector is destroyed or elements are removed.

### Capacity Operations

```c
size_t vector_size(ConstVector vec);           // Number of elements
size_t vector_capacity(ConstVector vec);       // Allocated capacity
bool vector_empty(ConstVector vec);            // Check if empty

VectorError vector_reserve(Vector vec, size_t new_capacity);
VectorError vector_shrink_to_fit(Vector vec);  // Trim excess capacity
size_t vector_max_size(void);                  // Maximum possible size
```

### Element Access

```c
void* vector_at(Vector vec, size_t index);
const void* vector_const_at(ConstVector vec, size_t index);
void* vector_front(Vector vec);                // First element
void* vector_back(Vector vec);                 // Last element
void* vector_data(Vector vec);                 // Raw data pointer
```

All access functions return `NULL` on error and set the error state via `vector_get_last_error()`.

### Modifiers

#### Adding Elements
```c
VectorError vector_push_back(Vector vec, const void* element);
VectorError vector_insert(Vector vec, size_t position, const void* element);
VectorError vector_insert_count(Vector vec, size_t position, size_t count, const void* element);
VectorError vector_insert_range(Vector vec, size_t position, const void* first, const void* last);
```

#### Removing Elements
```c
VectorError vector_pop_back(Vector vec);
VectorError vector_erase(Vector vec, size_t position);
VectorError vector_erase_range(Vector vec, size_t first, size_t last);
VectorError vector_clear(Vector vec);
```

#### Resizing
```c
VectorError vector_resize(Vector vec, size_t new_size);
VectorError vector_resize_value(Vector vec, size_t new_size, const void* value);
```

#### Bulk Operations
```c
VectorError vector_assign(Vector vec, size_t count, const void* value);
VectorError vector_assign_range(Vector vec, const void* first, const void* last);
VectorError vector_append(Vector dest, ConstVector src);
```

### Searching and Sorting

```c
size_t vector_find(ConstVector vec, const void* value, VectorCompareFunc compare);
size_t vector_find_if(ConstVector vec, bool (*predicate)(const void*));
bool vector_contains(ConstVector vec, const void* value, VectorCompareFunc compare);

VectorError vector_sort(Vector vec, VectorCompareFunc compare);
VectorError vector_reverse(Vector vec);
```

### Advanced Operations

```c
Vector vector_clone(ConstVector vec, VectorElementCopyFunc copy_func);
VectorError vector_remove_if(Vector vec, bool (*predicate)(const void*));
void vector_for_each(Vector vec, void (*func)(void*));
void* vector_detach_data(Vector vec, size_t* out_size);
VectorError vector_swap(Vector vec1, Vector vec2);
```

### Iterator Interface

```c
size_t vector_begin(ConstVector vec);          // Start iterator (0)
size_t vector_end(ConstVector vec);            // End iterator (size)
size_t vector_next(ConstVector vec, size_t iterator);
size_t vector_prev(ConstVector vec, size_t iterator);
```

Example iteration:
```c
for (size_t i = vector_begin(vec); i < vector_end(vec); i = vector_next(vec, i)) {
    int* elem = (int*)vector_at(vec, i);
    printf("%d ", *elem);
}
```

### Error Handling

```c
VectorError vector_get_last_error(Vector vec);
const char* vector_error_string(VectorError error);
```

Error codes:
- `VECTOR_SUCCESS` - Operation succeeded
- `VECTOR_ERROR_NULL_POINTER` - Null pointer provided
- `VECTOR_ERROR_ALLOCATION_FAILED` - Memory allocation failed
- `VECTOR_ERROR_OUT_OF_RANGE` - Index out of bounds
- `VECTOR_ERROR_INVALID_SIZE` - Invalid size specified
- `VECTOR_ERROR_EMPTY` - Vector is empty

## Usage Examples

### Integer Vector

```c
#include "vector.h"

int compare_int(const void* a, const void* b) {
    int ia = *(const int*)a;
    int ib = *(const int*)b;
    return (ia > ib) - (ia < ib);
}

int main() {
    // Create vector
    Vector vec = vector_create(sizeof(int), NULL);
    
    // Add elements
    int values[] = {5, 2, 8, 1, 9};
    for (int i = 0; i < 5; i++) {
        vector_push_back(vec, &values[i]);
    }
    
    // Sort
    vector_sort(vec, compare_int);
    
    // Access
    int* first = (int*)vector_front(vec);
    printf("First: %d\n", *first);
    
    // Cleanup
    vector_destroy(vec);
    return 0;
}
```

### String Vector

```c
void destroy_string(void* element) {
    char** str_ptr = (char**)element;
    if (str_ptr && *str_ptr) {
        free(*str_ptr);
    }
}

void* copy_string(const void* element) {
    const char** src = (const char**)element;
    if (!src || !*src) return NULL;
    char* new_str = malloc(strlen(*src) + 1);
    if (new_str) strcpy(new_str, *src);
    return new_str;
}

int main() {
    Vector vec = vector_create(sizeof(char*), destroy_string);
    
    // Add strings
    const char* str = "hello";
    char* str_copy = malloc(strlen(str) + 1);
    strcpy(str_copy, str);
    vector_push_back(vec, &str_copy);
    
    // Clone with proper copying
    Vector vec2 = vector_clone(vec, copy_string);
    
    vector_destroy(vec);
    vector_destroy(vec2);
    return 0;
}
```

### Using Predicates

```c
bool is_even(const void* element) {
    return (*(int*)element) % 2 == 0;
}

int main() {
    Vector vec = vector_create(sizeof(int), NULL);
    
    // ... add elements ...
    
    // Find first even number
    size_t pos = vector_find_if(vec, is_even);
    
    // Remove all odd numbers
    vector_remove_if(vec, is_even);  // Keep even
    
    vector_destroy(vec);
    return 0;
}
```

## Implementation Details

### Memory Growth Strategy

The vector uses an exponential growth strategy:
- Initial capacity: 8 elements
- Growth factor: 2x when capacity exceeded
- Prevents excessive reallocations while maintaining reasonable memory usage

### Thread Safety

This implementation is **not thread-safe**. For multi-threaded use, external synchronization is required.

### Memory Overhead

- Base structure: ~32 bytes per vector
- Per-element overhead: 0 bytes (only the element_size allocation)
- Growth: Capacity typically 1.5-2x of size

## Constants

```c
#define VECTOR_MIN_CAPACITY 8       // Minimum initial capacity
#define VECTOR_GROWTH_FACTOR 2      // Capacity multiplier on resize
```

## Performance Characteristics

| Operation | Time Complexity | Space |
|-----------|-----------------|-------|
| Push back | O(1) amortized | O(n) |
| Pop back | O(1) | O(1) |
| Insert | O(n) | O(1) |
| Erase | O(n) | O(1) |
| Access | O(1) | O(1) |
| Sort | O(n log n) | O(1) |
| Find | O(n) | O(1) |
| Clone | O(n) | O(n) |

## Memory Safety

The library includes several safeguards:

- **Null pointer checks** on all public functions
- **Overflow detection** in capacity calculations
- **Out-of-bounds detection** on element access
- **Automatic cleanup** via destroy functions
- **Bounds checking** on range operations

## Design Patterns

### Custom Destruction

For types requiring cleanup (e.g., dynamically allocated strings), provide a destroy function:

```c
void destroy_dynamic_string(void* element) {
    char** str = (char**)element;
    free(*str);
}

Vector vec = vector_create(sizeof(char*), destroy_dynamic_string);
```

### Custom Copying

For deep copies during cloning:

```c
void* copy_custom_struct(const void* element) {
    MyStruct* original = (MyStruct*)element;
    MyStruct* copy = malloc(sizeof(MyStruct));
    *copy = *original;  // Deep copy what's needed
    return copy;
}

Vector cloned = vector_clone(original, copy_custom_struct);
```

## Limitations

- **No generic comparison operators** for built-in types; must provide compare functions
- **Manual type casting** required due to void pointer usage
- **No template/macro system** for type safety at compile time
- **Index-based iteration only** (no pointer-based iteration)

## Files

- `vector.h` - Public API header
- `vector.c` - Implementation
- `main.c` - Example usage and tests

## License

[Specify your license here]

## Contributing

Contributions are welcome! Please ensure:
- Code follows the existing style
- All operations are tested
- Error handling is comprehensive
- Memory leaks are eliminated

## See Also

- C++ `std::vector` documentation
- C standard library `stdlib.h` functions
