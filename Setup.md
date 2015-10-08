# UNIX-like system
The program is developed with **fortran 95** and compiled under **gfortran**. To compile, execute

`>> cd path/to/workspace`
`>> make-diagnosis.sh`.

# Test
After setup, user may enter the directory **workspace/test/test1** and run the **test-setup.py** (Python 3.4 or higher required) by

`>> cd test/test1`
`>> python test-setup.py`

to generate necessary files **A.bin**, **B.bin**, **C.bin**, **bc_init.bin**, and **diag.txt**. Then, execute

`>> touch debug_mode_2` (enable complete debug message)
`>> ../../bin/diagnose < diag.txt`

to diagnose the test file input. After finish, it should output ****