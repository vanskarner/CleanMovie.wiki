Any system must be decomposed into:

![SystemDecomposition](https://user-images.githubusercontent.com/39975255/233870283-58628262-777c-4c02-8b10-78ef4dcd41fa.png)

1. **Politics**: Business rules and procedures, represents the value of the system.

	Here are:
	* Business entities
	* Use cases
	
2. **Details**: Infrastructure that represents the technical components of the system.

	Here are:
	* Devices
	* Database
	* Web
	* Framework
	* Communication protocols
	* Servers

The fundamental principle is to develop high-level policies without committing to the technical details of the system, allowing decisions on the details to be deferred for a long time. To achieve this purpose it is necessary to divide the system into horizontal layers that allow us to delimit the responsibility of each component, for example we can divide it:

* Critical business rules: How to calculate the interest on an account
* Application specific business rules: Such as validation of input fields
* UI
* Database

This division is just an example, because a composite system needs more than just these components.

This code organization does not mean that we divide the project into these modules, but rather it is a representation of how to think of the system as a set of components that will interact with each other. For example, all this division could be in a single module but maintaining the separation of concerns of each component.