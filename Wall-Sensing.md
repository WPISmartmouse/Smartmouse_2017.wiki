# Wall Sensing

## Wall Following

We need to follow the wall in order to drive straight,because odometery alone is not accurate enough. Our position along the corridor is known only by odometery, but our position left to right within the corridor is informed by our rangefinders and our odometery. We should use both to help us better drive straight. Binary IR cannot be used here, so either time-of-flight vl6180x (TOF), or analog sharp IR will be used.

## Wall Detection

This is binary, but must be done before we reach the cell so we can have time to turn if necessary. If we are moving 18cm/second, and we need to know what the walls in the next cell are like by the time the center of our wheels crosses into the cell.