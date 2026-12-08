# Peripheral Driver Design Notes

A reusable driver should expose a clear interface and hide hardware-specific details where practical.

## Typical responsibilities
- Validate configuration and arguments.
- Initialise the peripheral in a documented order.
- Provide read/write or start/stop operations.
- Define timeout and error behaviour.
- Handle status flags according to the reference manual.
- Document blocking/non-blocking behaviour.
- State concurrency and interrupt assumptions.
- Provide deinitialisation or recovery where appropriate.

## Suggested layering
Application â†’ service/protocol â†’ peripheral driver â†’ HAL/register layer â†’ MCU peripheral.

Keep application logic independent from register details where possible. Avoid mixing protocol parsing, GPIO configuration and product behaviour into one large source file.

## Review checklist
- [ ] Exact MCU and peripheral instance identified.
- [ ] Clock and pin configuration documented.
- [ ] Register/flag access matches reference manual.
- [ ] Timeouts and error codes defined.
- [ ] Buffer sizes and ownership documented.
- [ ] ISR work is bounded and appropriate.
- [ ] Concurrent access rules documented.
- [ ] Host or target tests added as appropriate.
- [ ] Build and toolchain versions recorded.
