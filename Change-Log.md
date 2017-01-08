# version 0.99
* Updated ToRun_ container list to utilize unique_ptr
* Updated Completed_ container list to utilize unique_ptr
This version officially removes all raw pointer usage. It is now 100% smart pointer compliant.

# version 0.98
* Fixed: A missed edge case where getInput() will not remind the user of the number of tasks remaining that he/she can execute if the user's input goes out of range instead of just being invalid.

* Updated: Instructor subclass of Profile class to utilize unique smart pointer (unique_ptr).

# version 0.97
* Updated: Student Subclass of Profile class to utilize unique smart pointer (unique_ptr)

# version 0.96
* Updated: Stimulations to be constructed using shared smart pointer (shared_ptr)

# version 0.96
* Fixed Bug with skip_lines file reading function not skipping blank line when reading Stimulation from task list if last line is blank.

* Improved error message display to show number of tasks in todo list when user enters an invalid input while executing tasks.

* Upgraded Stimulations to use std::shared_ptr smart pointers.

# version 0.95
Initial Gold master release