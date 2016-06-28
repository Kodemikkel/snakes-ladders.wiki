This is a template for creating files in our project, and should be followed.
Comments explain what is going on, and examples are listed below each comment.

The examples are exactly that, _examples_, and are in no way functional files. **Only use for references, and to order your own files.**

### General guidelines

**Although these are 'general guidelines' they should be followed at all times**

* Use comments to make your code easier to read for others, keep them short, but descriptive
* All comments should be positioned to the leftmost position, with exactly one space after '//'
* All comments should have one blank line above. It should not be positioned right under some code
* All names should be camelCase
* One tab should be exactly four spaces
* If methods need default values, set these in .h, not .cpp
* Accessing methods/members inside self should always be indicated using 'self->'
* Members are preferred private and should be interacted with using getters/setters. Only use 'public' members where it is absolutely necessary
* All lines should be limited to a maximum of 80 characters (exceptions allowed)
* All if/else statements should be written in such a way that the closing bracket of 'if' is on the line above 'else'

        if(condition) {
            // do something
        }
        else {
            // do something else
        }

### Example.h

    // Include all custom files needed - sorted alphabetically
        #include "Custom.h"
        #include "Custom1.h"

    // Include all Qt-dependencies needed - sorted alphabetically
        #include <QGraphicsView>
        #include <QSignalMapper>

    // Constructors - sorted from least to most arguments
        Example();
        Example(int exampleVal);

    // Getters - notice how it should start with 'get'
        int getPrivateVal();

    // Setters - notice how it should start with 'set'
        void setPrivateVal(int setToThisVal);

    // Public methods
        void publicMethod();

    // Public members
        int publicVal;

    // Events
        void event();

    // Signals
        void signal();

    // Private methods
        void privateMethod();

    // Private members
        int privateVal;

    // Protected methods
        void protectedMethod();

    // Protected members
        int protectedVal;

### Example.cpp

    // Include all custom files needed - sorted alphabetically
    // ('Example.h' and 'Game.h' should always be listed first if needed)
        #include "Example.h"
        #include "Game.h"
        #include "Example2.h"

    // Include all Qt-dependencies needed - sorted alphabetically
    // Avoid having duplicate includes in headers and source files
        #include <QBrush>
        #include <QColor>

    // If reference to game is needed
        extern Game * game;  
    // game-> can now be used to access members/methods in game object

    // Constructors - listed in the same order as in 'Example.h'
        Example() {}
        Example(int exampleVal) {}

    // All getters/setters/methods should be listed in their respective order
    // as set in 'Example.h'