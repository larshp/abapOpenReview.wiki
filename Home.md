# Welcome to the abapOpenReview wiki!

## Base
Will determine how many reviews are created

### Transport
One review will be created

### Developer
One review will be created per developer that is part of the transport request

This feature can be used when multiple developers are developing a program, note that each object must be assigned to a responsible developer, if there are multiple developers for the same object the conflict will be resolved via a popup.

### Object
One review per object in the transport will be created

If the changes in the transport are not directly related, this feature can be reduced to distribute the review work into multiple reviews. Useful for Unicode fixes or HANA fixes.

## CI Filter
Sets the option on which Code Inspector errors to show

## None
No filter, all errors will be shown

## Object
Only show errors that are related to the objects that are changed in the transport request

## Include
Only show errors that are related to the includes/methods changed in the transport request

## Lines
Only show errors that are related to the code lines changed
