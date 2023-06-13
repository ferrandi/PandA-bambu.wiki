WORK IN PROGRESS - This documentation is partial.

# Minimal Interface

Port Name | Direction | Size (bit)
-------|-------|-----------
Mout_oe_ram | output | 1
Mout_we_ram | output | 1
Mout_addr_ram | output | 32 / 64
Mout_Wdata_ram | output | 32 / 64
Mout_data_ram_size | output | 6 / 7
Mout_back_pressure | input | 1
M_DataRdy | input | 1 
M_RData_ram | input | 32 / 64
M_back_pressure | output | 1

Bambu can use a custom interface to exchange information between the accelerator and the external components that consist of the following ports:

* Mout_oe_ram is set to one when the accelerator wants to perform a read operation on the bus
* Mout_we_ram is set to one when the accelerator wants to perform a write operation on the bus
* Mout_addr_ram is the address of the external memory for the current operation
* Mout_Wdata_ram is the value to be written when a write operation is performed
* Mout_data_ram_size is the size of the value to be written when a write operation is performed
* Mout_back_pressure is set to one when the external components cannot perform the required operation and force the accelerator to redo the request in the next cycle
* M_DataRdy is set to one when an external operation is completed
* M_RData_ram is the value read by a read operation returned to the accelerator
* M_back_pressure is set to one when the accelerator cannot accept the answer from an operation and force the external component to resend the answer in the next cycle
