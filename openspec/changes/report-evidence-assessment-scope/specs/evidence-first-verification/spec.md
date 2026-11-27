## ADDED Requirements

### Requirement: Report assessed execution scope

The checker SHALL identify the requested scope and selected scenarios in its JSON and terminal output. It SHALL identify permanent capabilities outside that selection and distinguish checks that evaluated usable execution evidence from checks that lacked usable evidence. Existing exit codes and finding semantics SHALL remain compatible.

#### Scenario: Verify one capability during staged adoption [EVID-004]
Test-type: Integration

- **WHEN** a passing report verifies checkout while another capability uses a separate project check
- **THEN** the output identifies checkout as assessed and the other capability as outside the selection
- **AND** the existing check result and exit code remain available to CI
- **AND** disabled or unusable execution evidence cannot be described as assessed
