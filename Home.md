Welcome to the xlr-explorers wiki!

## Tasks
* Script changing data frame 
* Adapt python xbee library to XLR protocol
* Web interface to run on a Pi 

## Timeline

### Week 1: get familiar with the radios. get them talking. 
     - deliverables: document getting started (coolterm vs XCTU, drivers for usb adapter)

### Week 2: range testing, indoors, outdoors, line of sight. document what you’re doing.
     - how far can these things communicate with each other
     - what kinds of environments, elevation, etc. characterize the signal
     - drop the data rate, measure how it impacts range testing. serial interfacing
     - equipment: antennas + batteries
     - metadata: date + time, location, what antennas, what data rate was used.
          - tests within the building
          - good to know what is the maximum data rate you can use before you get packet loss
          - the result we want is, how does this thing respond in a real world environment e.g. first floor to fourth floor, fourth floor to outside.
          - python, java, arduino libraries that create the remote AT command data frames

### Week 3: distance measurement: indoors, outdoors, line of sight, etc.
     - deliverables: documentation
     - ATND 
     - ATNI (name your radio)

### Week 4: write some code, run it, get some distance back
     - deliverables: 

### Week 5: trilateration, finding a point in space. 
     - four radios could we do it in 3D

### Week 6: brainstorm use cases
     - fast explorations of ideas we have, try it out, don’t finish anything

### Week 7: expand explorations

### Week 8: published