# Agenda
* introduction
* FreeRTOS - bacics
* discussion on tool chain/licensing/task management/wiki/process
* discussion on development process
* discussion on testing environment and process
* functional design/mindstorming

# Management tools
We decided we will try with stack:
* Github - for the time being we add all contributors, if we decide on licensing it will probably be opened
* Trello - to manage tasks
* Wiki - documentation stored on Github Wiki
* Slack group - for quick communication

# Tool chain
Here is the list of proposed tools, some of them require our investigation

## Static analysis 
* Cppcheck
* clang
* pclint

## Code standards/doc
* MISRA-C - however it is not for free?
* DO-178B/C - it is not free too?
* Code Review - Pull-Requests
* Code documentation - Doxygen

## Building/CI
* cmake (should not be a problem on unix and windows)
* Jenkins

## Testing
* unit tests - gtest + gmock
-  x86 - QEMU (FreeRTOS emulator)
* functional/API test - Python (todo`s - link to design here)

# Functional design




