# Fusion 360

## Collaboration

Fusion 360 natively supports collaboration. For access the the team folder, create a fusion 360 account and email Nathan for access.

When you save aa file it will automatically be backed up to the cloud where the whole team can see it. The team will be using metric units which is enabled by default.

## Best Practices
### Naming

Unsurprisingly, naming is really beneficial bot just for your own reference, but for the entire team who will be using the components that you design. Give both objects, components, sketches, and files explicit names. The names of components will appear in larger designs when they are linked together

### Sketching

It's much easier to start from a sketch than it is to mold a object. Figure out your dimensions and constrain your sketch to them. If you need to change a dimension in the future, you should return to the sketch and alter the dimension. If done correctly, the change will propagate through your history and you won't have to change much more.

### Object based vs distance based extrudes and other commands

There are a few different ways to constrain an operation such as "extrude". The one you'll instinctively use is distance extrude (where you specify the number of mm you want to extrude). This is fine for most applications, but if you want life to be easy, try to extrude "to object" or "through" as much as possible. If you make changes in your design history, they will hopefully propagate more easily because of the reference extrusions, rather than distance.

## File Structure

### Purchased
This section is for the modeling of components that we will purchase off the shelves. This can include things such as our Raspberry Pi, the receiver, antennas, etc. Most of these components will be internal, but they will help with the fitting of components in the chassis.

### Manufactured
Manufactured components are components that we will be creating ourselves. Predominantly this means 3d printing.

### Hardware
In here are designs for hardware that we will use such as fasteners, hinges, etc.

### Drawings
This is where we will create drawing that may be needed to sent to third parties. We most likely won't have a need for this, but it is here just in case. This is NOT the location that you put sketches for manufactured parts. The drawing are created after a component is completed

### Data Sheets
Expectedly, any data sheets that we find for our components go here.