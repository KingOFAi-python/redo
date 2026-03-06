# Edge Case: Handling POST /students with Missing or Invalid Mark

## Edge Case Description

The specification states that `mark` is an **optional** parameter when creating a student via `POST /students`, but does not explicitly define:
1. What should happen if mark is not provided?
2. What is the default value for mark if omitted?
3. How should invalid mark values be handled?

## Implementation Decision

**Default mark value: 0**

When a student is created without a `mark` field in the request body, the system defaults the mark to `0`.

### Rationale

1. **Data Integrity**: Every student record must have a valid mark value. Using a default value of 0 ensures no NULL values are stored in the database, maintaining data consistency.

2. **Clear Semantics**: A mark of 0 clearly indicates "no mark assigned yet" and is semantically meaningful in an academic context, distinguishing it from an actual assessment result.

3. **Statistical Stability**: For the `/stats` endpoint, having a defined default prevents edge cases where operations like averaging would fail due to missing data.

4. **API Clarity**: Clients can submit incomplete data without requiring special handling, and the system provides a predictable response.

## Example Behavior

### Request without mark:
```json
POST /students
{
  "name": "John Doe",
  "course": "COMP1531"
}
```

### Response:
```json
{
  "id": 5,
  "name": "John Doe",
  "course": "COMP1531",
  "mark": 0
}
```

## Validation

Additionally, the implementation includes validation to:
- Reject requests with missing `name` or `course` fields (return 404)
- Reject requests with empty `name` or `course` strings (return 404)
- Reject non-numeric mark values (return 404)
- Handle invalid student IDs in PUT/DELETE operations gracefully
