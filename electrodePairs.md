calculates two indices of electrode numbers for electrode pairs; (application electrode, sensing electrode)
position in the vectors coresponds to the order of measurement of mutual capacitance of electrodes.

**usage:** [application, receiving] = electrodePairs(elecNum, all);

_elecNum_     - number of electrodes in the sensor
_all_         - 0 - without, 1 with repeting measurements (1-2 and 2-1)
 
_application_    - vector with application electrode numbers
_receiving_      - vector with sensing electrode numbers