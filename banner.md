The original command creates a large banner from the argument text and used a fixed hard-coded font which did not include
all ASCII characters.

Although the main intent of this repository was to convert the code from C to Swift while maintaining existing behavior,
in this case I felt that this particular command could be modernized.

The Swift version uses SwiftUI to render the argument text, and then convert the resulting pixel array to Xs creating
a banner.  In this way, the command takes arguments to specify the font family name and font size.  

There are currently no unit tests for this command.