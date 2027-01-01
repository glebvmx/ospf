# First OSPF task

Start with a deterministic fixture for the [initial boundary](DESIGN.md). No network access or privileged host operation is required for the fixture.

A 24-byte header and 20-byte Hello body admit zero neighbors. Adding a 4-byte router ID changes the declared length to 48. Reject a partial ID. Check that a valid Hello from the wrong area leaves the neighbor table unchanged.

Write down the expected result and the first invalid input before implementing the operation. For each case record the input, expected and actual output or rejection, source revision and test command. Report [proof obligations](PROOFS.md) separately. Documentation CI does not run protocol tests.
