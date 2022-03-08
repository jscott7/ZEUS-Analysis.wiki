# Compiler flags
I investigated changing the Fortran compiler optimisation from -O to -O3.
Simple timings were obtained by running the '96 analysis with the time command:

`time -p ./analysis.exe`

For both settings of the flag the time for a single '96 batch was around 47seconds
