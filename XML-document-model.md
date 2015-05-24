The root element of a faretra definition XML document is mapped to a FaretraDocument.
A FaretraDocument is supposed to contain a FaretraWizzard that consists of FaretraSteps.
Each FaretraStep represents a full functionality window that contains several user interface controls, the list of FaretraControl. FaretraControl is an interface that should be implemented by any extension control.

* FaretraDocument
    * FaretraWizzard
        * FaretraStep
            * FaretraControl

Functionality, along with input and output of each step can be chained with other steps in order to form a wizzard.