# APB Testcase Waveforms

The waveform images below were generated from the VCD trace produced by the APB simulation and grouped by the lab testcases.

## TC1 — Basic Write Operation

This case exercises a straightforward write transaction with no wait states. The master enters the setup phase, asserts the selected slave, and the slave captures the address and data on the access phase before returning to idle.
![TC1](waveforms/TC1.png)

## TC2 — Basic Read Operation

This case verifies a simple read transfer. The master drives the read control signals, the slave responds with the stored value at the requested address, and the returned data is captured by the master output.
![TC2](waveforms/TC2.png)

## TC3 — Address Decoding

This case checks address decoding. The write request targets different address ranges so the master selects the appropriate slave while the other slave remains inactive.
![TC3](waveforms/TC3.png)

## TC4 — Write with Wait States

This case introduces a delayed slave response during a write. The master stays in the enable phase until the slave asserts ready, showing that the transfer is held until completion.
![TC4](waveforms/TC4.png)

## TC5 — Read with Wait States

This case repeats the same delayed-response concept for a read transfer. The read data is not accepted until the slave eventually asserts ready, which demonstrates the master waiting for completion.
![TC5](waveforms/TC5.png)

## TC6 — Error Handling

This case targets an error condition with a write to a high-valued address. In the current RTL, the address is truncated to the lower 8 bits, so the simulation shows no PSLVERR assertion for the chosen input and the transfer completes as a normal write.
![TC6](waveforms/TC6.png)

## TC7 — Burst Transfers

This case performs a burst of successive write and read operations. The waveforms show the master and slave handling consecutive transactions without losing the control handshake.
![TC7](waveforms/TC7.png)

## TC8 — Out-of-Range Address

This case confirms the out-of-range-address scenario with a write to an address outside the intended range. Under the current implementation, the address is reduced to the lower 8 bits before the slave checks it, so the simulation shows no error flag for the selected value.
![TC8](waveforms/TC8.png)

## TC9 — Reset Behavior

This case validates reset behavior. When reset is asserted, the system clears the transfer state and returns the control signals to their inactive defaults until the reset is released.
![TC9](waveforms/TC9.png)

## TC10 — Randomized Transactions

This case stresses the interface with randomized read and write commands. The master and slave remain stable while alternating between different addresses and data values, which exercises the protocol under more varied conditions.
![TC10](waveforms/TC10.png)
