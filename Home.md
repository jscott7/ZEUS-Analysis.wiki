Welcome to the ZEUS-Analysis wiki!

This code was from my PhD analysis to measure the FL structure function of the Proton using Initial State Radiative events. My main interest in this is getting it to run on current (2022) hardware.

# Updates
## 2022-04-12
* Add data_preparation code. This is the EAZE job that loaded the event data from tape store and performed initial filtering and generation of Ntuple files. These files were then used as input into the FL analysis job.

## 2022-04-11
* Started fixing inconsistent indentation. This came from the old Microsoft/DEC Visual Fortran IDE

## 2022-03-08
* Cleanup Makefile and add flag descriptions
* Analysis of -O compiler optimisation flag

## 2022-02-22
* Fix bug when running multiple batches getting Segmentation fault on second batch. We need to free up histograms in the terminate module using `call hedelet(0)`

## 2022-02-07
* Added 96 ntuple files. Running 96 data with default steering card success. 
* Tried running 96/97 analysis. This will rerun for all steering cards. However a segmentation fault. Invalid memory reference error was shown on st961_2
* Added -fcheck=all -g to compiler options. This found in index out of bound error in lumitilt96 (fixed) and the segmentation fault was determined to be in isr_cuts96 in filling histogram 510 with MC electron energy.
* This happens even when I repeat the first, successful, cards file. Which suggests something is wrong with clearing up nutples between runs

## 2022-01-24
* First functional update to the code since Oct 2000. As part of refactoring to run on Linux instead of Windows/Visual Fortran, the steering cards are now loaded from a cards/ subdirectory instead of from the executable directory.

## 2021-12-15
* First commit to GitHub. Changes made to compile the code, see [my Blog entry for setting up the code to run on Linux](https://jscosblog.blogspot.com/2022/01/running-zeus-analysis-code.html)
