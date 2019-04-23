The overall strategy, which is subject to change (hence this Wiki):

* Open EM to other processes by moving it into a shared memory map.
* Write a client that can figure out where the EM buffer is located in shared memory and transfer it to another client.
* When receiving data from another system, write it into an EM buffer as appropriate.
* Develop a PLATO lesson that will read and write to the EM buffer as necessary.
* Develop a protocol to manage all this in a reasonable way.