# Simple JSON Library for C

A lightweight, dependency free JSON construction library written in C.

This library is designed for **low-memory embedded environments** where the goal is simply to **build flat (non-nested) JSON objects or arrays** for REST/HTTP transmission.

It intentionally does **not** support nested JSON structures to keep the memory footprint small and predictable.

---

## Features

* Create JSON **objects**: `{ "key": value }`
* Create JSON **arrays**: `[ value1, value2, ... ]`
* Append key/value pairs to objects
* Append values to arrays
* Supports value types:

  * String
  * Number
  * Boolean
  * Null
  * Preformatted JSON fragments (treated as raw text)
* Minimal memory usage
* No external dependencies
* Suitable for microcontrollers or low-resource systems

---

## Important Limitations

To maintain a very small code size and memory footprint:

### Not Supported

* **Nested JSON objects**
  Example: `{ "a": { "b": 1 } }`

* **Nested arrays**
  Example: `[ [1,2], [3,4] ]`

* **Escaping of special characters inside strings**

If your application needs full JSON features or arbitrary nesting, a full JSON library should be used instead.

---

## Target Use Cases

* Embedded Linux
* BusyBox environments
* IoT devices
* Low-RAM / low-CPU systems
* Preparing flat JSON payloads for REST APIs

---

## Tested Platforms

This library has been tested and verified on:

* **BusyBox Linux** (ARM 32-bit)
* **Linux Debian 9** (ARM 32-bit)

---

## Example Usage

### Creating a JSON Object

```c
char *obj = json_object_create();
json_object_append(&obj, "id", "42", JSON_NUMBER);
json_object_append(&obj, "name", "sensor", JSON_STRING);
json_object_append(&obj, "active", "true", JSON_BOOL);

printf("%s\n", obj);
// {"id":42,"name":"sensor","active":true}

json_free(obj);
```

### Creating a JSON Array

```c
char *arr = json_array_create();
json_array_append(&arr, "10", JSON_NUMBER);
json_array_append(&arr, "20", JSON_NUMBER);
json_array_append(&arr, "30", JSON_NUMBER);

printf("%s\n", arr);
// [10,20,30]

json_free(arr);
```

---

## Memory Footprint

The library uses a small dynamic buffer and grows only when values are appended.
`SAFETY_BUFFER` can be reduced or increased depending on system constraints.

## Test Cases

The library includes a simple test program (test/json_test.c) demonstrating basic usage with objects, arrays, and manually composed nested structures.

---

## License

MIT License (see source headers).


