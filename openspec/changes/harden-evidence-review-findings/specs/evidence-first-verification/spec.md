## MODIFIED Requirements

### Requirement: Compose compatible execution reports

Cliewen SHALL combine reports from different runners on the same clean Git revision and evidence scope. It SHALL preserve result metadata, input provenance, and each original runner exit code. Duplicate result identities and incompatible inputs SHALL fail composition. A failed source runner SHALL fail the aggregate even when all mapped tests passed.

#### Scenario: Combine proof across runners [EVID-003]
Test-type: Integration

- **WHEN** a project composes separate passing Unit and Slice reports for the same checkout criterion
- **THEN** the combined report retains both results and passes the matching capability check
- **AND** a failed runner remains visible in the combined report and fails the check
- **AND** stale, mismatched, or conflicting inputs are rejected
- **AND** too few inputs invalidate the previous report once the output is safe to replace

### Requirement: Report assessed execution scope

The checker SHALL identify the requested scope and selected scenarios in its JSON and terminal output. It SHALL identify permanent capabilities outside that selection and distinguish checks that evaluated usable execution evidence from checks that lacked usable evidence. Existing exit codes and finding semantics SHALL remain compatible.

#### Scenario: Verify one capability during staged adoption [EVID-004]
Test-type: Integration

- **WHEN** a passing report verifies checkout while another capability uses a separate project check
- **THEN** the output identifies checkout as assessed and the other capability as outside the selection
- **AND** the existing check result and exit code remain available to CI
- **AND** disabled or unusable execution evidence cannot be described as assessed
- **AND** invalid evidence reports preserve the requested and selected scope in the failure response
- **AND** ordinary Markdown files do not add entries to the capability lists
