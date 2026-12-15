## Student Record Management System
### Build a simple application that manages student records while handling possible errors.

**Requirements**:

1. **Create a Student struct with:**
- id: u32
- name: String
- age: u8
- score: f64

2. **Implement the following functions:**
- add_student()
- find_student()
- calculate_average_score()
- remove_student()

3. **Your application must handle the following situations:**
- A student cannot be added if their name is empty.
- A student cannot be added if their age is below 5 or above 100.
- A student's score must be between 0 and 100.
- Searching for a nonexistent student should return an appropriate error.
- Removing a nonexistent student should also return an error.