### Basic Security Requirements that need to be honoured by each API endpoint
* Parameters must be bounded (have size limits or upper and lower bounds)
* Every endpoint must be tenancy-aware. (i.e only relate to a single company)
* Every endpoint which does any form of data-writing/saving must be permission aware.
* All direct user input parameters (form data or otherwise) must be sanitized.
